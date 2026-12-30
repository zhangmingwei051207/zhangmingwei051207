<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/mingwei-dark.png">
  <img src="./assets/mingwei-light.png" alt="Mingwei Zhang — Web development and accessibility" width="100%">
</picture>

Hi, I’m **Mingwei Zhang**. I’m exploring web accessibility by building small tools that run in the browser.

## Inkpair · Color contrast checker

Pick a text color and a background to see which WCAG 2.2 contrast checks they pass. If the text falls short, Inkpair suggests a color that meets AA for normal text. You can copy the CSS or share the pair with a link.

**[Open Inkpair ↗](https://zhangmingwei051207.github.io/zhangmingwei051207/)** &nbsp; · &nbsp; [View source](https://github.com/zhangmingwei051207/zhangmingwei051207/blob/main/docs/index.html)

<a href="https://zhangmingwei051207.github.io/zhangmingwei051207/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/inkpair-dark.png">
    <img src="./assets/inkpair-light.png" alt="Inkpair preview showing blue text on a pale blue background and a contrast ratio of 6.26 to 1" width="100%">
  </picture>
</a>

### One shade makes a difference

On white, [`#777777`](https://zhangmingwei051207.github.io/zhangmingwei051207/#777777-FFFFFF) falls just short of AA for normal text at **4.48:1**. One step darker, [`#767676`](https://zhangmingwei051207.github.io/zhangmingwei051207/#767676-FFFFFF) passes at **4.54:1**. Try both to see the difference.

Built with **HTML**, **CSS** and **JavaScript**. Inkpair calculates [relative luminance](https://www.w3.org/TR/WCAG22/#dfn-relative-luminance) locally and checks the full ratio before rounding it for display.
