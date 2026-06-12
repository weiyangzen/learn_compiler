# Research: sources/linux/arch/arm64/kernel/pi/relocate.c

## Purpose
- Applies self-relocation fixups for arm64 position-independent startup code once the final runtime offset is known.
- Supports both ordinary `RELA` relative relocations and compressed `RELR` relocations.

## Important APIs/Data Structures
- External relocation ranges: `rela_start/rela_end` and `relr_start/relr_end`.
- `relocate_kernel(u64 offset)`: single exported initializer that patches in-memory addresses by adding the runtime offset.

## Control Flow
- Walks the `Elf64_Rela` table and applies only `R_AARCH64_RELATIVE` relocations by storing `r_addend + offset` at `r_offset + offset`.
- Returns early when RELR support is disabled or the image did not move.
- Otherwise decodes the RELR stream as alternating base addresses and bitmaps, incrementally adding `offset` to each referenced word.

## Dependencies
- Depends on ELF relocation definitions and on linker-provided relocation section boundaries.
- Uses `pi.h` declarations and kernel config checks such as `CONFIG_RELR`.

## Integration Points
- Runs during very early boot before normal relocation-independent kernel services are available.
- Complements `relacheck.c`, which ensures unsupported absolute relocations do not leak into this stage.

## Risks
- A wrong `offset` or malformed relocation tables corrupt executable and data addresses globally.
- RELR decoding assumes encoded odd/even semantics documented in the comment; incompatible toolchain output would break boot.

## Test/Build Signals
- No dedicated test harness here, but `reloc_test_core.c` and `reloc_test_syms.S` provide relocation-focused validation elsewhere in the same directory.
- Build-time presence of `CONFIG_RELR` changes the exercised path materially.

