# Research: sources/linux/lib/raid/xor/xor_impl.h

## Purpose

Defines the internal template interface and dispatcher-generation macros for RAID XOR implementations.

## Important APIs and Data Structures

- `struct xor_block_template` holds list linkage, name, measured speed, and `xor_gen` callback.
- `__DO_XOR_BLOCKS` and `DO_XOR_BLOCKS` generate source-count dispatchers over 2/3/4/5-argument low-level handlers.
- Declares generic templates plus `xor_register()` and `xor_force()`.

## Control Flow

- The generated dispatcher consumes `src_cnt` in chunks of up to four, calls the matching handler for one to four source buffers, then advances the source offset.
- Registration functions are implemented in `xor-core.c` and used by architecture headers.

## Dependencies

- Depends on `<linux/init.h>` and `<linux/minmax.h>`.
- Included by all generic and architecture-specific XOR implementation files.

## Integration Points

- This header is the contract between low-level kernels and the core static-call selector.
- It lets each architecture provide only 2-5-source primitives while supporting arbitrary source counts.

## Risks

- Handler naming is historical: `_handle1` handles one source buffer in addition to destination, while low-level function names often end in `_2` for destination plus one source.
- Changing struct layout or macro semantics affects every backend.

## Test and Build Signals

- Build signal is all XOR backends compiling through the macros.
- Runtime signal is correct handling of more than four source buffers in `xor_kunit`.
