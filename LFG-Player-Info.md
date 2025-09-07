# LFG Player Info

[中文版本](https://github.com/fang2hou/ElvUI_WindTools/wiki/%E9%A2%84%E7%BB%84%E5%BB%BA%E9%98%9F%E4%BC%8D%E7%8E%A9%E5%AE%B6%E4%BF%A1%E6%81%AF)

`LFGPlayerInfo` is a utility for generating player information with custom template.

## Template

The idea of template is from the trend of front-end engineering in recent years.

### Sample

```plain
{{classIcon:18}} {{specIcon:14,18}} {{classColorStart}}{{className}} ({{specName}}){{classColorEnd}}{{amountStart}} x {{amount}}{{amountEnd}}
```

## Available Components

### Texts

- `{{className}}`
  - Class Name (follow your client language)

- `{{specName}}`
  - Specialization Name (follow your client language)

- `{{amount}}`
  - The amount of players who has the specialization

### Icons

#### Class Icon

- `{{classIcon:SIZE}}`
  - Height and width are same.
  - Sample: `{{specIcon:14}}`
- `{{classIcon:HEIGHT,WIDTH}}`
  - It should be used if you want to get an icon with aspect ratio.
  - Sample: `{{specIcon:14,18}}`

#### Specialization Icon

- `{{specIcon:SIZE}}`
  - Height and width are same.
  - Sample: `{{specIcon:14}}`
- `{{specIcon:HEIGHT,WIDTH}}`
  - It should be used if you want to get an icon with aspect ratio.
  - Sample: `{{specIcon:14,18}}`

### Special Tags

#### Class Color

- `{{classColorStart}} ... {{classColorEnd}}`
  - The text between start and end will be colored with the class color.
  - Sample: `{{classColorStart}} some text here {{classColorEnd}}`

#### Amount
- `{{amountStart}} ... {{amountEnd}}`
  - The part between start and end will only be rendered if the amount is larger than 1.
  - Sample: `{{amountStart}} x {{amount}}{{amountEnd}}`
