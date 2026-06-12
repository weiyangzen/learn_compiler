# Research: sources/llvm-project/libunwind/src/Unwind-EHABI.h

## Purpose

This header declares the small public/internal interface needed by ARM EHABI-specific libunwind code. It is active only when `_LIBUNWIND_ARM_EHABI` is defined and provides helpers for ARM prel31 address decoding plus prototypes for the three standard ARM C++ EHABI personality routines.

## Important APIs/Data Structures

- `UNW_EXIDX_CANTUNWIND` is the ARM exception index table marker indicating that a function cannot be unwound.
- `signExtendPrel31(uint32_t data)` sign-extends the 31-bit ARM PC-relative value format used in `.ARM.exidx` and `.ARM.extab` data.
- `readPrel31(const uint32_t *data)` converts a prel31 word at a given address into the pointed-to absolute address.
- `__aeabi_unwind_cpp_pr0`, `__aeabi_unwind_cpp_pr1`, and `__aeabi_unwind_cpp_pr2` are declared with C linkage for EHABI personality routine integration.

## Control Flow

There is no runtime control flow beyond two inline address helpers. `signExtendPrel31()` preserves the low 31 bits and propagates bit 30 into the sign bit. `readPrel31()` adds the sign-extended offset to the address of the prel31 word, matching ARM EHABI relative pointer semantics.

The personality routine declarations are consumed by EHABI table discovery and by the implementation in `Unwind-EHABI.cpp`.

## Dependencies

The header includes `__libunwind_config.h`, then conditionally includes `stdint.h` and `unwind.h` for ARM EHABI builds. C++ builds wrap the personality routine prototypes in `extern "C"` to preserve ABI symbol names.

## Integration Points

`Unwind-EHABI.cpp` includes this header for prel31 helpers and personality routine declarations. `UnwindCursor.hpp` also uses the prel31 helpers and `UNW_EXIDX_CANTUNWIND` while searching ARM unwind sections and mapping table entries to personality handlers.

## Risks

The helpers cast pointer addresses through `uint32_t`, which is appropriate for ARM EHABI's 32-bit address model but would be wrong outside that target context. Incorrect sign extension would break every EHABI table lookup. The header intentionally hides its contents behind `_LIBUNWIND_ARM_EHABI`; users expecting these helpers in non-EHABI builds will not see them.

## Test/Build Signals

Validation is mostly compile-time and integration-oriented: ARM EHABI builds should compile with the expected declarations, non-EHABI builds should not expose them, and tests that locate `.ARM.exidx` entries indirectly validate `signExtendPrel31()` and `readPrel31()`.
