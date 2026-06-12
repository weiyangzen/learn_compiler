# Research: sources/linux/samples/rust/rust_driver_pci.rs

## Purpose
Demonstrate a Rust PCI driver using typed MMIO registers, BAR mapping, and PCI config-space reads.

## Important APIs/Data Structures
Defines typed registers in `regs` with `register!`, `Bar0 = pci::Bar<{ regs::END }>`, `TestIndex`, and `SampleDriver` with PCI device reference, BAR devres, and selected test index.

## Control Flow
Probe enables PCI memory, sets bus mastering, maps BAR0, writes the test index, reads offset/data/count registers, writes a byte to a dynamic offset, logs config-space fields, and stores state. Unbind resets the test index; pinned drop logs removal.

## Dependencies
Requires Rust, PCI support, and QEMU `pci-testdev`.

## Integration Points
Integrates Rust PCI matching, typed register access, BAR resource management, config-space register declarations, and driver unbind callbacks.

## Risks
`try_write8` handles dynamic offsets, but behavior depends on `pci-testdev` register semantics. The sample ID table is narrow.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_RUST_DRIVER_PCI`; runtime logs include data-match count and config-space values.
