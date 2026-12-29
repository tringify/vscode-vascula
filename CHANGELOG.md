# Changelog

## 1.2.2

Brings validation, completion and hovers up to date with theme tools v0.1.145.

- **Filters:** `customer_has_tag` and `customer_in_group` show something only to signed-in customers with a tag or in a group.

## 1.2.1

Brings validation, completion and hovers up to date with theme tools v0.1.142.

- **CTX names:** `shopping` and the pickup, exchange and undelivered parcel fields are gone; they were always empty.
- **Hosted forms:** `shopping_mode_set` is gone.

## 1.2.0

Brings validation, completion and hovers up to date with theme tools v0.1.141.

- **Matching on translated pages:** CTX fields with the merchant's own words: `source_metafields`, `source_title`, `source_name` and `source_slug`, and `source_label` on option values, filters and filter values.
- **Migrations:** `copy_setting` starts a new setting with the value of one that stays.

## 1.1.0

Brings validation, completion and hovers up to date with theme tools v0.1.137.

- **Setting types:** `metaobject` and `metaobject_list` (custom content, with `metaobject_type`) and `review`.
- **Setting fields:** `translatable`, for text that is the same in every language, and `info`, the help text under a setting.
- **Filters:** `date_passed`, `days_since`, `days_until` and `emphasize`.
- **CTX names:** `blog_author`, `blog_tag`, `collections`, `metaobject`, `metaobject_list`, `metaobjects`, `review_photos` and `storefront`.
- **Theme settings:** the `remove_section` migration in `config/settings_schema.json`.
- Hosted forms and CTX fields match the current platform.

## 1.0.1

- Publish to Open VSX via trusted publishing alongside Visual Studio Marketplace.

## 1.0.0

First release.

- **Highlighting** for `.vasc` files and section sources (`src/sections/<name>/body.html`): output, tags, comments, whitespace control, filters and named arguments, markup inside HTML attributes, `<style>` and `<script>`, and the `{% schema %}` block as JSON.
- **Editing:** bracket matching, auto-closing, comment toggling, folding, and snippets for every tag, a section, a theme block and a setting.
- **Section schema validation** as you type, generated from the theme author contract (`tringify theme contract`): errors for what an upload rejects, warnings for likely mistakes (`vascula.schemaHints`).
- **Completion and hovers** for schema fields, setting types and `ctx_needs` names; Vascula and Tringify filters; tags; hosted form kinds and their fields; setting ids; and CTX fields.
- **Theme files:** JSON validation and completion for `theme.json`, templates and style templates, `config/settings_schema.json`, presets, metafield definitions and `src/sections/*/schema.json`.
