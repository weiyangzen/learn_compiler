# Research: sources/linux/arch/riscv/kernel/vendor_extensions/mips_hwprobe.c

## Purpose
Exports MIPS vendor-extension presence to the RISC-V hwprobe interface.

## Important APIs/Data Structures
- `hwprobe_isa_vendor_ext_mips_0(struct riscv_hwprobe *pair, const struct cpumask *cpus)`: fills one hwprobe pair.
- `VENDOR_EXTENSION_SUPPORTED(...)` macro: common helper that inspects per-hart vendor bitmaps and sets vendor-specific keys.
- Uses `riscv_isa_vendor_ext_list_mips.per_hart_isa_bitmap`.

## Control Flow
- The function delegates almost all logic to `VENDOR_EXTENSION_SUPPORTED`.
- The macro scans the requested CPUs and emits `VENDOR_EXT_KEY(XMIPSEXECTL)` when the extension is uniformly present according to the bitmap set.

## Dependencies
- Depends on the descriptor object from `mips.c`.
- Uses generic hwprobe UAPI headers plus vendor-specific MIPS UAPI definitions.

## Integration Points
- Plugs the MIPS vendor extension table into the kernel hwprobe reporting path.
- Couples kernel-internal per-hart bitmaps to user-space visible hwprobe keys.

## Risks
- If bitmap initialization and hwprobe key definitions diverge, user-visible capability reporting will be wrong.
- The macro hides control flow, so behavior changes in shared hwprobe helpers affect this file indirectly.

## Test/Build Signals
- Built with `CONFIG_RISCV_ISA_VENDOR_EXT_MIPS`.
- The main signal is whether hwprobe callers can retrieve the expected vendor key without symbol or linkage failures.
