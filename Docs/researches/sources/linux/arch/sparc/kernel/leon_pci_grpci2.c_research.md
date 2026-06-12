# Research: sources/linux/arch/sparc/kernel/leon_pci_grpci2.c

## Purpose
This file implements the GRPCI2 LEON PCI host bridge driver. It handles host-mode validation, capability/BAR programming, config-space accesses, PCI/error/DMA interrupt routing across multiple GRPCI2 IRQ modes, and platform-driver probing.

## Important APIs and Data Structures
- Hardware state: `struct grpci2_regs`, `struct grpci2_barcfg`, `struct grpci2_cap_first`, and `struct grpci2_priv`.
- Config-space accessors: `grpci2_cfg_r8/r16/r32()` and `grpci2_cfg_w8/w16/w32()`.
- Linux PCI hooks: `grpci2_read_config()`, `grpci2_write_config()`, and `grpci2_ops`.
- IRQ support: `grpci2_pci_flow_irq()`, `grpci2_err_interrupt()`, the GRPCI2 irqchip, and `grpci2_build_device_irq()`.
- Probe/init path: `grpci2_of_probe()`, `grpci2_of_driver`, `grpci2_init()`.

## Control Flow
`grpci2_of_probe()` validates that exactly one host is supported, maps registers, checks capability bits for host/master mode, records IRQ mode, parses optional OF properties (`barcfg`, `irq_mask`, `reset`), derives PCI memory/I/O/config windows, and reserves the corresponding resources.

`grpci2_hw_init()` optionally resets the bus, clears status, programs AHB master mappings, reads the GRPCI2 capability pointer, toggles byte-twisting, configures target BARs either from user-supplied data or defaults, and enables host memory/mastering behavior. Interrupt handling then depends on hardware IRQ mode: in shared modes the parent LEON virq is retargeted to `grpci2_pci_flow_irq()` and child virqs are synthesized; in fully separated modes the file reuses LEON virqs directly and unmasks PCI INTx lines in hardware. Finally it enables error signaling and calls `leon_pci_init()`.

## Dependencies
- LEON interrupt-layer hooks for reprogramming parent virqs.
- Generic OF/platform/PCI support and GRPCI2-specific device-tree properties.
- LEON bypass register access, section symbols, and physical-memory assumptions.

## Integration Points
- Common PCI enumeration flows through `leon_pci_init()`.
- The driver matches `"GAISLER_GRPCI2"` and `"01_07c"` via a `subsys_initcall()` platform driver.
- IRQ routing behavior is tightly coupled to LEON IRQ semantics and the GRPCI2 hardware's `irq_mode` encoding.

## Risks
- There is a likely probe-time property bug: the `irq_mask` property path writes into `do_reset` instead of `irq_mask`, so masking behavior may be wrong.
- Global singleton state (`grpci2priv`) again prevents multi-host support.
- Busy-wait polling for config completion assumes hardware progress and can stall around DMA/config interactions.
- Interrupt-mode handling is complex and mixes shared, unique, and DMA/error cases.

## Test/Build Signals
- `subsys_initcall(grpci2_init)` registers the driver.
- Probe-time logs expose host mode, window layout, and target BAR configuration, which are useful runtime signals.
- PCI enumeration and working INTx delivery are the main practical success criteria.
