# Research: sources/linux/arch/alpha/kernel/sys_rx164.c

## Purpose
Provides Alpha `RX164` platform support on the Polaris base. The file covers interrupt mask programming, runtime vector decoding, and PCI IRQ routing.

## Important APIs/Data Structures
- `struct alpha_machine_vector rx164_mv`: platform descriptor.
- IRQ hooks: `rx164_update_irq_hw`, `rx164_enable_irq`, `rx164_disable_irq`, `rx164_device_interrupt`, `rx164_init_irq`.
- PCI routing hook: `rx164_map_irq`.

## Control Flow
During boot, `rx164_init_irq` prepares the interrupt controller and attaches the per-IRQ chip methods. Runtime hardware vectors are decoded by `rx164_device_interrupt`, including fallback to `isa_no_iack_sc_device_interrupt` for ISA-style sources. PCI probing later asks `rx164_map_irq` to convert slot/pin values into Linux IRQ numbers.

## Dependencies
- Linux PCI/kernel headers and Alpha Polaris support.
- Shared vector hooks: `polaris_machine_check`, `polaris_init_arch`, `common_init_rtc`, `common_init_pci`, and `common_swizzle`.
- Generic Alpha ISA interrupt helper `isa_no_iack_sc_device_interrupt`.

## Integration Points
- Registered through `rx164_mv` and `ALIAS_MV(rx164)`.
- Generic PCI and IRQ subsystems call into the installed hooks.

## Risks
- IRQ decoding depends on platform vector meanings that are not obvious from generic Alpha code.
- The file has no custom shutdown path, so recovery from board-specific interrupt mistakes is limited to runtime behavior.
- Incorrect use of the ISA no-IACK helper would affect legacy devices only, making regressions sporadic.

## Test/Build Signals
- Build must resolve Polaris support symbols.
- Runtime checks are correct PCI IRQ assignment and stable interrupt handling on RX164 hardware.
