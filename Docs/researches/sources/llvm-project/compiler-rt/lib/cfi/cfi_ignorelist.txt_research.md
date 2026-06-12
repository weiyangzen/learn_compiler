# Research: sources/llvm-project/compiler-rt/lib/cfi/cfi_ignorelist.txt

## Purpose
Lists CFI ignorelist patterns that suppress instrumentation or checks for selected runtime, libc, and loader symbols.

## Important APIs/Data Structures
- ignorelist patterns: `_ZSt20get_temporary_buffer*`, `*get_temporary_buffer@.*@std@@*`, `*__addressof*`, `*xmemory0`, `*xstddef`, `_ZNSt23_Sp_counted_ptr_inplace*`.

## Control Flow
There is no runtime control flow; sanitizer tooling consumes these pattern entries while deciding what to instrument or ignore.

## Dependencies
- no local include dependencies are visible beyond this file’s declarative content.

## Integration Points
Integrated with UBSan/CFI instrumentation, sanitizer_common platform services, ELF loader metadata, and cross-DSO runtime check callbacks.

## Risks
- overbroad patterns can hide real CFI issues, while narrow patterns can break builds or runtime checks in low-level libraries.

## Test/Build Signals
- source file size observed: 17 lines.
- validated by CFI/UBSan runtime tests covering cross-DSO checks and loader interactions.
