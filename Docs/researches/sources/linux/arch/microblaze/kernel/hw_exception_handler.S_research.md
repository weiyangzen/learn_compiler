# Research: sources/linux/arch/microblaze/kernel/hw_exception_handler.S

## Purpose
Implements the primary MicroBlaze hardware exception vector table and the first-level exception handlers, including special handling for unaligned accesses and MMU-related faults.

## Important APIs/Data Structures
Defines `_MB_HW_ExceptionVectorTable`, `_hw_exception_handler`, `handle_unaligned_ex`, `full_exception_trapw`, `ex_handler_unhandled`, multiple MMU fault handlers, and temporary exception scratch storage such as `pt_pool_space` and `ex_tmp_data_loc_*`.

## Control Flow
The top-level handler saves a minimal register set into a temporary pool, reads MSR/ESR/EAR, extracts the exception class, indexes `_MB_HW_ExceptionVectorTable`, and branches to the corresponding low-level handler. For most synchronous faults it restores state and re-enters the common C trap path. The unaligned path decodes ESR bits to determine load/store width and destination/source register handling, performs byte-wise emulation when possible, and falls back to higher-level handlers when virtual-memory conditions are unsafe.

## Dependencies
Depends on exception/ESR bit definitions, register offsets, MMU constants, and the common entry/return machinery from `entry.S`.

## Integration Points
This is the hardware-facing front end for `full_exception_trap`, unaligned traps, page-fault paths, and later signaling/crash policy in the C exception handlers.

## Risks
It manually emulates faulting instructions and manipulates partially saved state, so even small layout or opcode-decoding mistakes can corrupt execution. The temporary pool approach also assumes exception serialization is sufficient for the targeted environment.

## Test/Build Signals
Build signals are the explicit vector table contents and optional debug counters. Runtime signals are successful dispatch of unaligned/MMU exceptions into the common fault logic.
