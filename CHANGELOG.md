# Changelog

## 4.2.1 - 2026-12-28

### Fixed
- Fixed an error when passing an OKLCH color separated by spaces to a filter, including the output of `toOklch`.

## 4.2.0 - 2026-12-11

### Deprecated
- Deprecated Color Mixer in favour of [Forest](https://verbb.io/craft-plugins/forest), which is also free. Color Mixer will remain available for Craft 5, but it won't be released for Craft 6. See [Other Plugins](https://verbb.io/craft-plugins/forest/docs/v1/get-started/other-plugins#color-mixer) to compare the Color Mixer and Forest syntax.

## 4.1.3 - 2026-11-01

### Fixed
- Fixed the `complementary` filter returning the wrong color for hues above 120°.

## 4.1.2 - 2026-09-14

### Changed
- Updated documentation for clearer, more consistent guidance.

## 4.1.1 - 2026-04-16

### Changed
- Fix incorrect version tagged.

## 4.1.0 - 2026-04-11

### Added
- Add `toOklch` Twig filter for OKLCH conversion.
- Add `toCmyk` Twig filter for CMYK conversion.

### Changed
- Bump `ozdemirburak/iris:^4.0`.

## 4.0.0 - 2024-05-11

### Changed
- Now requires PHP `8.2.0+`.
- Now requires Craft `5.0.0+`.

## 3.0.1 - 2025-07-18

### Changed
- Misc cleanup.

## 3.0.0 - 2022-06-25

### Added
- Add more conversion filters for different formats.

### Changed
- Now requires PHP `8.0.2+`.
- Now requires Craft `4.0.0+`.
- Migration to `ozdemirburak/iris` to better handle colours.

### Removed
- Removed `gradientColors` and `gradient`. These can be easily constructed without the need for Twig filters.

## 2.0.0 - 2022-06-25

### Changed
- Migration to `verbb/color-mixer`.
- Now requires Craft 3.7+.

## 1.0.0 - 2018-07-19

### Added
- Initial release
