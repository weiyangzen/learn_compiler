# Research: sources/gcc/libgo/runtime/go-unwind.c

## Purpose
This file is libgo’s DWARF/libunwind bridge for panic/recover and stack-map-driven GC scanning. It throws and rethrows Go exceptions through the system unwinder, implements the GCC personality routine for Go frames, parses LSDA metadata, and optionally extracts stack maps from unwind tables.

## Important APIs/data structures
- `throwException`, `rethrowException`, `unwindExceptionSize`: exception lifecycle entrypoints exported to Go.
- `PERSONALITY_FUNCTION` (`__gccgo_personality_v0` or `__gccgo_personality_sj0`): unwinder callback for Go frames.
- `__gccgo_personality_dummy`: LSDA-only personality for stack maps without exception handling.
- LSDA parsing helpers: `encoded_value_base`, `read_uleb128`, `read_sleb128`, `read_encoded_value`, `parse_lsda_header`.
- `lsda_header_info`: decoded metadata for landing pads, type tables, and call-site tables.
- Stack-map support: `GO_FUNC_SENTINEL`, `_stackmap`, `findstackmaps`, `scanstackwithmap`, `probestackmaps`.

## Control flow
For panic unwinding, Go allocates storage sized by `unwindExceptionSize`, stores it in `g->exception`, and calls `throwException`. That function aligns the buffer, stamps the Go-specific exception class, and invokes `_Unwind_RaiseException` or the SJLJ/alternate variant. `rethrowException` resumes the same header from `runtime_g()->exception`.

The personality function runs during search and cleanup phases. It parses the frame LSDA, finds the matching call-site entry for the current IP, distinguishes cleanup-only frames from handler frames, marks `g->exception` and `g->isforeign`, and installs the landing pad by setting unwind registers and IP. ARM EABI and SJLJ each get dedicated conditional paths.

For GC stack maps, `findstackmaps` parses LSDA type tables looking for a sentinel first entry that marks a Go function. `scanstackwithmap` then drives `_Unwind_Backtrace`, skipping non-Go frames, failing hard on missing maps outside the signal stack, and invoking `runtime_scanstackblockwithmap` with the decoded bitmap data. `probestackmaps` performs a startup probe to decide whether unwind-based stack maps are usable on the current toolchain/runtime combination.

## Dependencies
- `unwind.h` and the target unwinder ABI.
- `runtime.h` for `G`, panic state, atomic helpers, GC scan callbacks, and fatal reporting.
- DWARF EH encoding rules and LSDA layout.
- Extensive compile-time conditionals for ARM EABI, SJLJ exceptions, `HAVE_GETIPINFO`, and libunwind ABI variants.

## Integration points
- Central to Go panic/recover when libgo uses system unwinding.
- Feeds GC stack scanning when `runtime_usestackmaps` is enabled.
- Cooperates with compiler-emitted LSDA/type info and stack-map payloads.
- Uses `runtime_g()`, `runtime_throw`, `runtime_printf`, and `runtime_scanstackblockwithmap`.

## Risks
- Very sensitive to compiler-emitted unwind metadata format; a mismatch between compiler and runtime breaks panic unwinding or GC safety.
- Many architecture/ABI branches mean regressions can be target-specific and hard to detect.
- Missing stack maps in a normal Go frame trigger `runtime_throw("no stack map")`, which is intentionally fatal.
- Foreign exceptions are supported, but mixed-language unwinding remains subtle around `g == NULL`, search-phase semantics, and landing-pad register setup.

## Test/build signals
- Build behavior depends on exception model (`__USING_SJLJ_EXCEPTIONS__`, `__ARM_EABI_UNWINDER__`) and unwinder capabilities (`HAVE_GETIPINFO`).
- Presence of `probestackmaps` indicates runtime auto-detection rather than unconditional use of stack maps.
- Functional validation comes from panic/recover tests, unwinding across mixed Go/C++ frames, and GC correctness under stack-map-enabled builds; the file itself contains no standalone test harness.
