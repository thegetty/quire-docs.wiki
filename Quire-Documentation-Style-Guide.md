## Language and grammar

- File types in text are capitalized (“Markdown”) or all caps when they are an acronym (“PDF”, “YAML”, “EPUB”)
- YAML has “attributes” and “values”
- We prefer “directories” over “folders”
- Headings should be active: “Structuring Your Publication” rather than “Publication Structure”
- Keep in mind that both Level 2 and 3 headings (`##` and `###` in Markdown) are used to create navigation links at the top of every page.

## Code styling

Code styling can be added with the Markdown standard of wrapping it with a single tick ` for inline formatting, or three ticks ``` for a standalone block of code. 

Within running text, the following types should always be formatted as code:

- Specific file and directory names
- CLI commands
- YAML attributes and values

## Callout boxes

Callout boxes can be created to highlight small portions of text by wrapping it with the `{{< q-class "box" >}}` shortcode. Adding "box warning" or "box tip" and using a markdown-formatted list will add a large warning or tip icon to the box.

```
{{< q-class "box tip" >}}

- Here’s a great tip ...

{{ /q-class }}
```
