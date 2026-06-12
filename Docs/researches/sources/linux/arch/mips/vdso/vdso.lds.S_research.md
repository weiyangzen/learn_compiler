# Research: sources/linux/arch/mips/vdso/vdso.lds.S

## Purpose
Defines the linker layout, program headers, discarded sections, and exported versioned symbols for the MIPS vDSO shared object.

## Important APIs/Data Structures
- linker symbol `__etext`
- linker symbol `_etext`
- linker symbol `etext`
- linker symbol `_end`
- linker symbol `end`
- section `.mips_abiflags`
- section `.reginfo`
- section `.hash`
- section `.dynsym`
- section `.dynstr`

## Control Flow
- Section placement proceeds in explicit order: `.mips_abiflags` -> `.reginfo` -> `.hash` -> `.dynsym` -> `.dynstr` -> `.note` -> `.text` -> `.eh_frame_hdr`.

## Dependencies
- Included headers: `asm/sgidefs.h`, `asm/vdso/vdso.h`, `vdso/datapage.h`.
- Layout depends on linker-script includes: `asm/sgidefs.h`, `asm/vdso/vdso.h`, `vdso/datapage.h`.

## Integration Points
- Exports versioned symbols, so userspace ABI and kernel-side vDSO symbol lookup depend on this script matching the compiled object set.
- Defines ELF program headers consumed by the runtime loader or by host-side validation tools.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.
- Linker scripts encode layout contracts directly; a misplaced section, symbol, or PHDR can create failures that only appear at boot or userspace load time.
- vDSO code must preserve userspace ABI, ELF shape, and relocation-free constraints simultaneously, so even minor cleanups can break old toolchains or loaders.

## Test/Build Signals
- The primary signal is whether the link succeeds and the resulting image passes the consumer checks imposed later in the boot or vDSO pipeline.
