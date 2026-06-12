# Research: sources/linux/include/linux/mbus.h

## Purpose
Declares Marvell MBUS DRAM target/window information and address-decode management APIs. It abstracts SoC-specific MBUS windows for peripherals, PCIe, XOR, and DRAM mapping.

## Important APIs/Data Structures
- `struct mbus_dram_target_info` describes the DRAM target ID and up to four chip-select windows with MBUS attributes, base, and size.
- PCI/PCIe window flags include `MVEBU_MBUS_PCI_IO`, `MVEBU_MBUS_PCI_MEM`, and `MVEBU_MBUS_PCI_WA`.
- `MVEBU_MBUS_NO_REMAP` indicates no remap-capable decode window is required.
- APIs include DRAM info lookup, IO/DRAM window lookup, window add/delete, PCIe aperture retrieval, CPU target save, and DT/init helpers, with config-dependent stubs.

## Control Flow
Platform code initializes MBUS with SoC and physical ranges, then drivers query DRAM/IO target attributes or add/remove decode windows for peripherals. On unsupported configs, stubs return `NULL` or `-EINVAL`.

## Dependencies
Includes `linux/errno.h` and forward-declares `struct resource`. APIs use `phys_addr_t`, `u32`, `u8`, and `size_t` from normal kernel include context.

## Integration Points
Integrates ARM/Marvell platform setup, PCIe aperture management, DMA-capable peripherals, and DT initialization. `CONFIG_PLAT_ORION` and `CONFIG_MVEBU_MBUS` control whether real implementations are available.

## Risks
Decode windows are physical address ABI; overlapping or wrong target/attribute values can break device DMA. Stubs may compile on non-MBUS platforms but return failure, so callers must check errors. `MVEBU_MBUS_NO_REMAP` is a magic value, not a valid remap address.

## Test/Build Signals
Build signals include Orion/MVEBU platform configs and drivers that call MBUS helpers. Runtime validation should check DRAM chip-select decoding, PCIe IO/MEM apertures, DT init, window add/delete error handling, and no overlap in active decode windows.
