# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/octeon_console.c

## Purpose
`octeon_console.c` implements host access to Octeon bootloader/PCI console memory and firmware download. It locates the firmware-exposed PCI console named block in Octeon bootmem, maps console buffers through BAR1, sends bootloader commands, polls console output, extracts U-Boot version text, validates LiquidIO firmware bundles, writes firmware images into Octeon memory, and invokes the firmware boot command.

## Important APIs/Data Structures
- Bootloader mailbox addresses: `BOOTLOADER_PCI_READ_BUFFER_*` and owner constants `OCTEON_PCI_IO_BUF_OWNER_*`.
- Bootmem structures: local `struct cvmx_bootmem_desc`, `struct octeon_pci_console`, and `struct octeon_pci_console_desc`.
- `octeon_init_consoles()` finds `__pci_console`, configures BAR1 static mapping, and records console descriptor state.
- `octeon_add_console()` reads a console descriptor, schedules polling work, optionally enables debug console output, and marks the console active.
- `octeon_console_send_cmd()` waits for bootloader ownership, writes a command into Octeon memory, transfers ownership, and waits for acceptance.
- `octeon_download_firmware()` validates `struct octeon_firmware_file_header`, downloads image payloads, appends host UTC time to `bootcmd`, and sends the command.

## Control Flow
Bootmem lookup starts by reading `BOOTLOADER_PCI_READ_DESC_ADDR` to cache `oct->bootmem_desc_addr`, validating descriptor version, then scanning named block descriptors until the requested name matches. Console initialization maps the found block and reads the number of available consoles.

Adding a console reads per-console buffer addresses and size, queries U-Boot version by redirecting stdout to PCI and issuing `version`, starts delayed `check_console()` polling, and optionally sends the debug enable command. Polling reads available bytes from the console ring, prints complete lines with leftover buffering, and reschedules itself every 100 ms.

Firmware download validates size, magic, header CRC, version prefix, and image count. It then writes each image to its descriptor address in 4 MiB chunks, appends `time_sec` and `time_nsec` to the boot command, and sends the resulting command through the bootloader console path.

## Dependencies
- Linux PCI, netdevice logging, CRC32, timekeeping, memory allocation, and delayed work APIs.
- LiquidIO memory access helpers from `octeon_mem_ops.h`.
- Device state and console storage from `octeon_device.h`.
- Firmware container layout from `liquidio_image.h` and version constants from `liquidio_common.h`.

## Integration Points
- `octeon_device.h` declares console and firmware APIs used by device initialization code.
- Chip-specific `fn_list.bar1_idx_setup()` supplies BAR1 mapping for console named block access.
- `octeon_download_firmware()` is the bridge between firmware file loading and bootloader command execution.
- Console work uses `oct->console_poll_work[]` and `struct octeon_console` fields embedded in `struct octeon_device`.

## Risks
- `octeon_remote_lock()` and unlock are empty placeholders, so concurrent host accesses rely on higher-level serialization.
- `octeon_download_firmware()` appends to `h->bootcmd` in the firmware buffer; read-only input would fault and reused buffers are mutated.
- The firmware download path checks header CRC but does not verify each image descriptor CRC in this file.
- Console leftover handling appends into a fixed buffer and depends on bounded reads; changes must preserve termination and length checks.
- Bootloader waits are polling-based and can fail if ownership registers are stale or memory access is unavailable.

## Test/Build Signals
- Build with firmware download and console support enabled for LiquidIO.
- Runtime signals include successful `__pci_console` lookup, console count logging, U-Boot version print, firmware version print, image load logs, and successful boot command send.
- Negative tests should cover missing console named block, bootloader ownership timeout, invalid firmware magic/CRC/version/count, and overlong boot command after time append.
