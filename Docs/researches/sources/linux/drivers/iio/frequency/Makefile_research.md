# Research: sources/linux/drivers/iio/frequency/Makefile

## Purpose
This Makefile maps IIO frequency-driver Kconfig symbols to their compiled objects.

## Important APIs and Data Structures
Object rules cover `ad9523.o`, `adf4350.o`, `adf4371.o`, `adf4377.o`, `admfm2000.o`, `admv1013.o`, `admv1014.o`, `admv4420.o`, and `adrf6780.o`.

## Control Flow
Kbuild includes each object when the matching `CONFIG_*` symbol is enabled. Entries are maintained alphabetically as the file comment requires.

## Dependencies
The file depends on Kbuild and the Kconfig symbols defined in `sources/linux/drivers/iio/frequency/Kconfig`.

## Integration Points
It connects the frequency Kconfig menu to compilation of the listed SPI/platform frequency and converter drivers.

## Risks
Adding or renaming driver files requires synchronized Kconfig and Makefile updates. `adrf6780.o` is present even though that source file is outside this worker scope.

## Test/Build Signals
For each enabled symbol, the expected corresponding object should be present in the build. Disabling symbols should omit their objects without affecting unrelated frequency drivers.
