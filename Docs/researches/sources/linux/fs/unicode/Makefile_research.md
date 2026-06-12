# Research: sources/linux/fs/unicode/Makefile

## Purpose
This Makefile describes how the Unicode normalization subsystem, generated UTF-8 data table, KUnit tests, and host-side table generator are built.

## Important APIs/Data Structures
`unicode-y` combines `utf8-norm.o` and `utf8-core.o` into the Unicode object. `obj-$(CONFIG_UNICODE)` builds `utf8data.o`, while the KUnit option builds `tests/utf8_kunit.o`. `hostprogs += mkutf8data` builds the generator. `targets += utf8data.c` declares the generated target.

## Control Flow
When `CONFIG_UNICODE` is non-empty, the directory adds `unicode.o`. The normal path copies `utf8data.c_shipped` to `utf8data.c`. If `REGENERATE_UTF8DATA=1` is passed, the build runs `mkutf8data` with UCD input files (`DerivedAge.txt`, `DerivedCombiningClass.txt`, `DerivedCoreProperties.txt`, `UnicodeData.txt`, `CaseFolding.txt`, `NormalizationCorrections.txt`, and `NormalizationTest.txt`) and writes the generated C file.

## Dependencies
The build depends on Kbuild object aggregation, host program support, `if_changed`, and `FORCE`. Regeneration depends on Unicode Character Database text files being present in this directory.

## Integration Points
The Makefile connects `Kconfig` symbols to `utf8-core.c`, `utf8-norm.c`, `utf8data.c`, `mkutf8data.c`, and the KUnit test. The generated `utf8data.c` supplies the `utf8_data_table` symbol consumed by runtime Unicode loading.

## Risks
The checked-in shipped data is used unless regeneration is explicitly requested, so data updates require both UCD inputs and `REGENERATE_UTF8DATA=1`. The rule naming includes both `utf8-data.o` and `utf8data.o` forms, so changes should preserve existing Kbuild target expectations. Missing UCD text files break regeneration but not the shipped-data build path.

## Test/Build Signals
Build signals include successful builds with `CONFIG_UNICODE` built-in and modular, successful KUnit object inclusion, and a regeneration build that produces `utf8data.c` from UCD inputs. A data-path signal is that the generated or copied `utf8data.c` compiles and exports `utf8_data_table`.
