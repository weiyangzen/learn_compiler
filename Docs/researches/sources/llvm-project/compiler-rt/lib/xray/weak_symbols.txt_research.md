# Research: sources/llvm-project/compiler-rt/lib/xray/weak_symbols.txt

## Purpose

`xray/weak_symbols.txt` records weak XRay option hook symbols for explicit weak-symbol processing.

## Important APIs and Data Structures

It lists `___xray_default_options`, `___xray_fdr_default_options`, `___xray_basic_default_options`, `___xray_profiling_default_options`, and `___xray_log_init_mode`.

## Control Flow

Build tooling consumes the list to mark default option and mode-selection hooks weak so users can provide overrides.

## Dependencies

It depends on corresponding weak hook declarations/definitions in the XRay flags and log initialization code.

## Integration Points

The file participates in XRay runtime packaging and symbol export/weak handling, similar to UBSan's weak symbol list.

## Risks

Symbol spelling and platform underscore decoration must be exact. Missing weak hooks prevent user-defined defaults from taking effect.

## Test and Build Signals

Build signals are weak symbol metadata being accepted. Runtime signals are user-provided default option hooks overriding the runtime defaults for XRay modes.
