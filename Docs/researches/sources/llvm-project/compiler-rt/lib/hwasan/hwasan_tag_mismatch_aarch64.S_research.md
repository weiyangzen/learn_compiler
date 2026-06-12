# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_tag_mismatch_aarch64.S

## Purpose

`hwasan_tag_mismatch_aarch64.S` is the AArch64 assembly bridge from compiler-emitted HWASan check stubs to the C++ tag-mismatch reporter. It saves the machine state expected by the runtime and handles compatibility with old outlined checks that did not perform short-tag checks.

## Important APIs and Data Structures

The file defines `__hwasan_tag_mismatch` and `__hwasan_tag_mismatch_v2`. The important data structure is the shared 256-byte stack frame built jointly by the `__hwasan_check_*` stub and this function, containing saved argument registers, frame pointer, link register, and general-purpose registers.

## Control Flow

The legacy `__hwasan_tag_mismatch` entry computes the one-past-end granule position from the encoded access info, reloads the shadow byte through `x9`, checks short-tag validity, and compares the real tag from the last granule byte with the pointer tag. If the short-tag check passes, it restores `x0`, `x1`, and `sp`, then returns to resume execution. Otherwise it falls through to the mismatch path. The v2 path sets CFI state, saves remaining registers into the preallocated frame, passes `sp` in `x2`, and calls `__hwasan_tag_mismatch4`, which is not expected to return.

## Dependencies

The file depends on `sanitizer_asm.h`, `builtins/assembly.h`, AArch64 register conventions, HWASan shadow mapping assumptions used by outlined checks, and backend-generated `__hwasan_check_*` stack layout.

## Integration Points

LLVM AArch64 code generation emits calls to these symbols for failed memory tag checks. `__hwasan_tag_mismatch4` consumes the saved frame for unwinding and diagnostics.

## Risks

Stack layout, CFI offsets, register save order, and shadow-base register assumptions are ABI contracts with generated code. A mismatch can produce bad reports, impossible unwinds, or corrupted execution. Short-tag compatibility makes changes especially sensitive.

## Test/Build Signals

Build signals are AArch64 assembly success, correct symbol sizes, and BTI/PAC/GCS property emission. Runtime signals are accurate HWASan tag-mismatch reports, correct local/register reconstruction, and compatibility with old and new outlined check symbols.
