# Research: sources/llvm-project/compiler-rt/lib/hwasan/scripts/hwasan_symbolize

## Purpose

`hwasan_symbolize` is an offline Python symbolization tool for HWAddressSanitizer logs. It resolves code frames, stack-history records, build IDs, source paths, and potential stack object references, with optional HTML/linkification support.

## Important APIs and Data Structures

The ELF helpers parse 64-bit little-endian section headers and GNU build-id notes using constants such as `Ehdr_size`, `Shdr_size`, and `NT_GNU_BUILD_ID`. The main class is `Symbolizer`, which tracks the `llvm-symbolizer` subprocess, symbol search prefixes, source-prefix rewrites, build-id index, HTML mode, last access address/tag, tag dump bytes, and stack-object candidate offsets.

## Control Flow

`main()` parses command-line options, discovers symbol and source roots, locates `llvm-symbolizer`, optionally builds a build-id index, then streams stdin line by line. Each line may update the last access state, feed tag-dump parsing, process stack-history records, or be symbolized as a normal call-stack frame. `Symbolizer` sends `FRAME` and `CODE` commands to `llvm-symbolizer` and rewrites output paths before printing.

## Dependencies

The script depends on Python 3 modules `argparse`, `glob`, `hashlib`, `html`, `json`, `mmap`, `os`, `pathlib`, `re`, `struct`, `subprocess`, and `sys`. It also depends on an external `llvm-symbolizer` binary and HWASan log formats.

## Integration Points

The CMake script registers this helper with the HWASan runtime. It is tailored to HWASan diagnostics such as tag-mismatch lines, memory tag dumps, and "Previously allocated frames" records.

## Risks

The ELF parser intentionally supports only 64-bit little-endian ELF. Regexes are tightly coupled to HWASan output format. Build-id collisions are detected by hashing, but missing symbols or symbolizer failure degrades output. HTML linkification assumes `file:line` shaped paths.

## Test/Build Signals

Signals include executable script installation, successful symbolizer discovery, correct build-id indexing over symbol roots, meaningful frame expansion from sample HWASan reports, and correct stack-object annotations with and without `--ignore-tags`.
