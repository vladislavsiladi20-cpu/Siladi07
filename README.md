import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

public class Main {
    public static void main(String[] args) {
        // Диалоговое окно выбора разрешения с JRadioButton
        JFrame dummy = new JFrame(); // не показываем, просто для родителя
        JDialog dialog = new JDialog(dummy, "Выбор разрешения", true);
        dialog.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
        dialog.setLayout(new BorderLayout());

        // Панель с радиокнопками
        JPanel radioPanel = new JPanel(new GridLayout(5, 1));
        ButtonGroup group = new ButtonGroup();
        String[] resolutions = {"640x480", "800x600", "1024x768", "1280x720", "1920x1080"};
        JRadioButton[] radioButtons = new JRadioButton[resolutions.length];
        // По умолчанию выбран первый
        radioButtons[0] = new JRadioButton(resolutions[0], true);
        group.add(radioButtons[0]);
        radioPanel.add(radioButtons[0]);
        for (int i = 1; i < resolutions.length; i++) {
            radioButtons[i] = new JRadioButton(resolutions[i]);
            group.add(radioButtons[i]);
            radioPanel.add(radioButtons[i]);
        }

        // Кнопка OK
        JButton okButton = new JButton("OK");
        okButton.addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {
                String selected = null;
                for (JRadioButton rb : radioButtons) {
                    if (rb.isSelected()) {
                        selected = rb.getText();
                        break;
                    }
                }
                if (selected != null) {
                    String[] wh = selected.split("x");
                    int width = Integer.parseInt(wh[0]);
                    int height = Integer.parseInt(wh[1]);
                    dialog.dispose(); // закрываем диалог
                    dummy.dispose(); // закрываем родительское окно (невидимое)

                    // Создаём главное окно с выбранным размером
                    JFrame mainFrame = new JFrame("Главное окно – " + selected);
                    mainFrame.setSize(width, height);
                    mainFrame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
                    mainFrame.setLocationRelativeTo(null);
                    mainFrame.setVisible(true);
                }
            }
        });

        // Панель для кнопки
        JPanel buttonPanel = new JPanel();
        buttonPanel.add(okButton);

        dialog.add(radioPanel, BorderLayout.CENTER);
        dialog.add(buttonPanel, BorderLayout.SOUTH);
        dialog.pack();
        dialog.setLocationRelativeTo(null);
        dialog.setVisible(true);
    }
}
