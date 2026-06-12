# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/scripts/sancov.py

## Purpose
`sancov.py` is a utility for reading, merging, printing, unpacking, raw-unpacking, and diffing sanitizer coverage PC data files.

## Important APIs/Data Structures
CLI modes are `merge`, `print`, `unpack`, `rawunpack`, and `missing`. Important helpers include `MagicForBits()`, `ReadMagicAndReturnBitness()`, `ReadOneFile()`, `Merge()`, `MergeAndPrint()`, `UnpackOneFile()`, `UnpackOneRawFile()`, `GetInstrumentedPCs()`, and `PrintMissing()`.

## Control Flow
The script reads magic words to determine 32- or 64-bit PC records, merges PC sets, writes merged binary sancov streams, unpacks packed module/pid blobs, maps raw PCs back to module-relative sancov files using `.map` files, or compares covered PCs from stdin against instrumented call sites found by objdump.

## Dependencies
It depends on Python standard modules `array`, `bisect`, `glob`, `os.path`, `struct`, `subprocess`, and `sys`, plus external shell tools `objdump` and `grep` for `missing` mode.

## Integration Points
It supports sanitizer coverage workflows and tests by converting runtime coverage outputs into printable or mergeable forms.

## Risks
Binary parsing is endian-sensitive and strict about magic values. `missing` mode uses shell pipelines and regexes tied to objdump syntax and sanitizer coverage call names. Raw unpack assumes `.sancov.raw` and matching `.sancov.map` naming.

## Test/Build Signals
Runtime signals include stderr summaries for file reads and merges, correct binary magic in merged output, extracted module `.sancov` files, and printed missing PC offsets for instrumented binaries.
