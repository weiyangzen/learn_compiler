# Research: sources/linux/arch/mips/include/asm/sn/sn0/hubmd.h

## Purpose
This header defines the IP27 hub Memory/Directory (MD) register map, memory-bank sizing model, protection/performance fields, and typed views of directory and memory error structures.

## Important APIs/Data Structures
The file exposes a very large macro surface: base offsets for MD control, protection, refresh, migration, error, DIMM-init, MOQ, Microlan, performance, and UART/uController registers; size encodings for memory banks (`MD_SIZE_*`, `MD_SIZE_BYTES`, `MD_SIZE_MBYTES`); and field masks for major registers such as `MD_MEMORY_CONFIG`, `MD_REFRESH_CONTROL`, `MD_MOQ_SIZE`, and `MD_FANDOP_CAC_STAT`. It also defines many typed structs/unions for error and directory formats, including `md_dir_error`, `md_mem_error`, `md_proto_error`, shared/exclusive directory-entry views, `bddir_entry`, `dir_mem_entry`, and performance selector/counter unions.

## Control Flow
There is no function body, but the file encodes the control model for memory and directory hardware. Software can size memory banks, initialize DIMMs, adjust refresh behavior, inspect migration candidates, clear protocol/directory/memory errors, examine BDDIR directory entries, and select or read MD performance counters. Configuration changes and diagnostics therefore flow directly through the register/bit definitions provided here.

## Dependencies
The header is part of the SN0 hub family and assumes generic hub access infrastructure plus `UINT64_CAST` and related support from surrounding SN headers. `CONFIG_SGI_SN_N_MODE` also changes `MD_MEM_BANKS`, making the header dependent on the platform mode selected at build time.

## Integration Points
Memory initialization, error handling, ECC/directory diagnostics, migration heuristics, hub Microlan access, and performance monitoring on IP27 all integrate through this header. `asm/sn/agent.h` indirectly depends on the `MD_MLAN_CTL` register defined here.

## Risks
This is one of the most hardware-sensitive headers in the subset. It mixes initialization controls, live error registers, and on-the-wire directory formats, so mistakes can corrupt memory interpretation or mask real faults. The dual use of values in both software and firmware/assembly contexts makes layout and bit-field stability especially important.

## Test/Build Signals
Build signal: successful compilation of IP27 memory-init, error-handling, and diagnostic code using the MD register model. Runtime signals are correct memory-bank discovery, stable refresh/init behavior, meaningful error decoding, and sane directory/performance-counter reads.
