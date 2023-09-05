# Welcome to the TestingNodeChart wiki!

## Test

XAML:

            <Window ...
                    xmlns:weave="clr-namespace:Autodesk.Weave.Wpf.ElementProperties;assembly=Autodesk.Weave.Wpf"
                    weave:FrameworkElementProperties.WeaveTheme="WeaveLightGray"
                    weave:FrameworkElementProperties.ApplyWeaveStyles="True">
                    ...
            </Window>
            

### Test

`<style type="text/css" media="screen">`
  `.container {`
    `margin: 10px auto;`
    `max-width: 600px;`
    `text-align: center;`
  `}`
  `h1 {`
    `margin: 30px 0;`
    `font-size: 4em;`
    `line-height: 1;`
    `letter-spacing: -1px;`
  `}`
`</style>`

`<div class="container">`
  `<h1>404</h1>`

  `<p><strong>Page not found :(</strong></p>`
  `<p>The requested page could not be found.</p>`
`</div>`