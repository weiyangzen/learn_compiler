# Research: sources/llvm-project/libunwind/src/Unwind-wasm.c

## Purpose

This file implements libunwind's WebAssembly exception handling support when `__WASM_EXCEPTIONS__` is defined. WebAssembly stack unwinding is performed by the VM rather than by walking native frames in libunwind, so this file mainly provides the throw primitive, a landing-pad communication context, and the small set of `_Unwind_*` APIs needed by the wasm C++ personality.

## Important APIs/Data Structures

- `struct _Unwind_LandingPadContext` stores the landing-pad index, LSDA address, and selector value exchanged between compiler-generated landing pads and the personality routine.
- `thread_local struct _Unwind_LandingPadContext __wasm_lpad_context` is the per-thread communication channel used by generated wasm EH code.
- `_Unwind_CallPersonality()` is called from generated landing pads and invokes `__gxx_personality_wasm0()`.
- `_Unwind_RaiseException()` throws the exception object using `__builtin_wasm_throw`.
- The inline assembly block defines the canonical `__cpp_exception` wasm tag for 32-bit or 64-bit wasm.
- `_Unwind_SetGR`, `_Unwind_GetIP`, `_Unwind_SetIP`, `_Unwind_GetLanguageSpecificData`, `_Unwind_GetRegionStart`, and `_Unwind_DeleteException` provide the subset of personality-facing APIs needed on wasm.

## Control Flow

`_Unwind_RaiseException()` does not perform a software phase 1 or phase 2 walk. It invokes the wasm `throw` instruction with tag index zero and the `_Unwind_Exception` pointer.

When control reaches generated landing-pad code, that code has already populated `__wasm_lpad_context` with the landing-pad index and LSDA. It calls `_Unwind_CallPersonality()`, which resets the selector and calls `__gxx_personality_wasm0()` with the exception object and the landing-pad context cast as `_Unwind_Context`.

The personality reads the LSDA through `_Unwind_GetLanguageSpecificData()`, derives a synthetic IP through `_Unwind_GetIP()`, and writes the selector through `_Unwind_SetGR(index == 1)`.

## Dependencies

The file depends on `config.h`, `unwind.h`, `<stdbool.h>`, and `<threads.h>`. It requires compiler support for WebAssembly exceptions, `thread_local`, `__builtin_wasm_throw`, and wasm assembly `.tagtype`. Architecture branches distinguish `__wasm32__` and `__wasm64__`.

## Integration Points

Compiler-generated wasm landing pads integrate through `__wasm_lpad_context` and `_Unwind_CallPersonality()`. The C++ personality `__gxx_personality_wasm0()` performs LSDA matching using this synthetic context. The canonical `__cpp_exception` tag must be defined exactly once within the final wasm module, so this file assumes a single libunwind instance.

## Risks

This path intentionally lacks normal libunwind frame walking. Code that expects `_Unwind_SetIP()` or `_Unwind_GetRegionStart()` to have native semantics will not work on wasm. The global tag definition creates a one-definition integration constraint for wasm modules. The synthetic IP uses a landing-pad-index convention (`lpad_index + 2`) that must match compiler and personality expectations.

## Test/Build Signals

This file is active only with `__WASM_EXCEPTIONS__`. Useful tests include wasm throw/catch, LSDA matching through generated landing pads, selector propagation via `_Unwind_SetGR`, wasm32 and wasm64 tag generation, and link tests ensuring exactly one `__cpp_exception` tag definition.
