# Research: sources/libunwind/include/tdep-riscv/libunwind_i.h

## Purpose
Defines the internal RISC-V target layer for libunwind, including address-size-aware ELF selection, signal-context tracking, and DWARF access helpers.

## Important APIs/Data Structures
- Include-time logic selects `elf64.h` or `elf32.h` based on `__riscv_xlen`.
- `unw_tdep_frame_t` is empty.
- `struct unw_addr_space` stores accessors, `big_endian`, `addr_size`, cache-generation state, and debug-frame tracking.
- `struct cursor` embeds `dwarf_cursor`, classifies signal frames, stores signal addresses, validation state, and a `ucontext_t *`.
- Local and remote `dwarf_getfp`, `dwarf_putfp`, `dwarf_get`, and `dwarf_put` helpers implement register/memory access.
- The header exposes `tdep_init_mem_validate` in addition to standard init hooks.

## Control Flow
- Compile-time branching rejects unsupported address sizes.
- Local mode dereferences register locations directly from `tdep_uc_addr`.
- Remote FP access includes a critical branch on `__riscv_xlen == __riscv_flen`; unsupported width mismatches fail with `#error "FIXME"`.
- Signal-frame control distinguishes ordinary frames from Linux RT signal frames.

## Dependencies
- Includes `<libunwind.h>`, `<stdatomic.h>`, `mempool.h`, `dwarf.h`, and the XLEN-selected ELF header.
- Depends on toolchain macros such as `__riscv_xlen` and `__riscv_flen`.

## Integration Points
- Bridges generic DWARF unwinding with RISC-V-specific context access and remote memory accessors.
- Uses address-space `big_endian` and `addr_size` to parameterize remote reading, though current configs assume little-endian.

## Risks
- The file contains explicit `FIXME`s for remote cross-address-size support and floating-point width mismatches.
- Signal-frame support is limited to Linux RT signal frames.
- Incorrect XLEN/FLEN assumptions will either fail builds or produce bad FP access behavior.

## Test/Build Signals
- Build signal: supported 32-bit or 64-bit RISC-V targets compile, with matching FLEN where required.
- Runtime signal: unwinding through normal and Linux RT signal frames recovers integer state correctly; FP behavior requires explicit validation where FLEN handling matters.
