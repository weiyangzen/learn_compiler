# Research: sources/linux/arch/powerpc/platforms/powernv/opal-lpc.c

## Purpose
`opal-lpc.c` implements PowerNV LPC bus access using OPAL firmware calls and optionally exposes raw LPC spaces through debugfs. It also chooses between direct-memory-mapped LPC and special firmware-mediated I/O operations.

## Important APIs/Data Structures
- `opal_lpc_in{b,w,l}()` and `opal_lpc_out{b,w,l}()`: basic firmware-backed LPC I/O primitives.
- `struct ppc_pci_io opal_lpc_io`: alternate PowerPC port-I/O backend installed when LPC is not directly mapped.
- `struct lpc_debugfs_entry`: identifies one LPC address space (`OPAL_LPC_IO`, `OPAL_LPC_MEM`, `OPAL_LPC_FW`) for debugfs files.
- `lpc_debug_read()` / `lpc_debug_write()`: raw userspace accessors with endian/alignment handling.

## Control Flow
- `opal_lpc_init()` searches for the primary `ibm,power8-lpc` node and records its chip id.
- If the DT node has `ranges`, the bus is memory-mapped and `isa_bridge_init_non_pci()` is used.
- Otherwise the code installs `ppc_pci_io = opal_lpc_io` and marks `isa_io_special = true`, forcing LPC accesses through OPAL.
- If debugfs is enabled, `opal_lpc_init_debugfs()` creates `lpc/io`, `lpc/mem`, and `lpc/fw` files under `arch_debugfs_dir`.

## Dependencies
- OPAL LPC read/write firmware APIs.
- PowerPC ISA bridge setup, `ppc_pci_io`, and ISA special-I/O hooks.
- Linux debugfs, OF parsing, and userspace access helpers.

## Integration Points
- Platform-level LPC selection happens early in the PowerNV machine setup.
- Debugfs gives privileged userspace a direct firmware transport for LPC register inspection and modification.
- Non-mapped mode affects all subsequent ISA/port-I/O users by swapping the global `ppc_pci_io` backend.

## Risks
- Raw debugfs access exposes firmware, memory, and I/O spaces with write capability; misuse can destabilize hardware immediately.
- The endian conversion logic is subtle because OPAL right-justifies sub-word data in BE words.
- `opal_lpc_chip_id` is global and single-instance; the file explicitly supports only one LPC bus even though firmware can expose more.

## Test/Build Signals
- `machine_device_initcall(powernv, opal_lpc_init_debugfs)` covers debugfs setup when enabled.
- Boot logs distinguish mapped vs non-mapped LPC buses.
- Functional validation includes working ISA I/O in non-mapped mode and correct reads/writes through debugfs files.
