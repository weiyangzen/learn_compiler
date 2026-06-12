# Research: sources/gcc/libgomp/config/nvptx/libgomp-nvptx.h

## Purpose
Defines the small ABI contract shared between NVPTX device libgomp code and the host-side NVPTX plugin for reverse offload.

## Important APIs/Data Structures
- Macro `GOMP_REV_OFFLOAD_VAR` names the shared symbol `__gomp_rev_offload_var`.
- `struct rev_offload` contains function pointer, map count, pointer arrays, size arrays, kind arrays, and device number fields.
- Compile-time size assertions require 16-bit `short` and 64-bit `size_t`/pointer.

## Control Flow
- No runtime logic; this header defines data layout only.

## Dependencies
- Requires fixed-width integer types to be visible from surrounding includes.

## Integration Points
- Included by `nvptx/target.c` and host plugin code so both sides agree on reverse-offload payload layout.

## Risks
- Any layout drift would break host/device communication immediately.
- The hard `#error` constraints mean unusual ABIs must not use this contract without conversion.

## Test/Build Signals
- Build failure on incompatible ABI is intentional.
- Reverse-offload feature tests are the runtime signal.
