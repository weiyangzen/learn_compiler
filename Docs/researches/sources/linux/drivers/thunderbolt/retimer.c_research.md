# Research: sources/linux/drivers/thunderbolt/retimer.c

## Purpose

`retimer.c` discovers, registers, manages, and updates USB4 retimer devices below USB4 ports. It uses sideband transactions to enumerate retimers, expose device/vendor/NVM sysfs attributes, stage and authenticate retimer firmware updates, and remove retimer child devices when ports disconnect.

## Important APIs and Data Structures

- Public APIs: `tb_retimer_nvm_read()`, `tb_retimer_scan()`, and `tb_retimer_remove_all()`.
- Device type: `tb_retimer_type` with sysfs attribute group and release callback.
- Internal lifecycle helpers: `tb_retimer_add()`, `tb_retimer_remove()`, `tb_port_find_retimer()`, and `retimer_match()`.
- NVM helpers: `tb_retimer_nvm_add()`, `tb_retimer_nvm_validate_and_write()`, and `tb_retimer_nvm_authenticate()`.
- Sysfs attributes: `device`, `vendor`, `nvm_version`, and `nvm_authenticate`.
- Retimer state lives in `struct tb_retimer`: index, vendor/product IDs, auth status, owning port, domain pointer, NVM pointer, and upgrade capability.

## Control Flow

`tb_retimer_scan()` broadcasts retimer enumeration on a USB4 port, immediately reads authentication status for each possible index, enables inbound sideband transactions when needed, determines the last on-board retimer, skips cable retimers, and registers missing on-board retimers if requested. It then disables inbound sideband transactions when appropriate.

`tb_retimer_add()` reads sideband vendor and product IDs, allocates and initializes `struct tb_retimer`, determines whether NVM upgrade is supported based on on-board status and sector size, registers a child device under the USB4 port, adds NVM devices if possible, enables runtime PM, and initializes debugfs.

NVM sysfs writes stage data through `tb_nvm_write_buf()`. Writing `nvm_authenticate` can authenticate only, write only, or write and authenticate. The code gets runtime PM, tries the domain lock, sets inbound sideband transactions, validates and writes the staged image if needed, starts authentication, stores returned authentication status when available, and unwinds sideband state on validation/write-only/error paths.

## Dependencies

- `sb_regs.h` for USB4 sideband register and opcode definitions.
- `tb.h` for retimer structures, USB4 sideband/NVM helpers, NVM helpers, PM constants, logging, bus type, and debugfs hooks.
- Linux PM runtime, delay, and restartable syscall helpers.

## Integration Points

- Switch removal calls `tb_retimer_remove_all()` for each port.
- USB4 port setup/scanning code calls `tb_retimer_scan()` to keep retimer child devices in sync with hardware.
- Common NVM functionality is delegated to `nvm.c`, while actual transport uses USB4 port retimer sideband operations.
- Retimer devices are children of the owning USB4 port device and appear on the Thunderbolt bus with type `thunderbolt_retimer`.

## Risks

- Retimer accessibility changes during authentication; failures after authentication starts can be expected and must not always be treated as fatal.
- Sideband enable/disable behavior depends on whether the USB4 port device is offline; wrong sequencing can lose communication with retimers.
- `mutex_trylock()` returns `restart_syscall()` under contention, so userspace must be prepared for interrupted sysfs operations.
- Only on-board retimers are upgradeable; cable retimer handling is deliberately skipped for registration/update.
- `TB_MAX_RETIMER_INDEX` changes with debugfs lane margining, which changes scan depth and possible child devices.

## Test and Build Signals

- Build requires USB4 sideband helper declarations and NVM support.
- Runtime scan should log new retimer devices with vendor/product IDs and create expected sysfs attributes.
- NVM upgrade tests should cover authenticate-only, write-only, write-and-authenticate, invalid image, absent NVM, and disconnected retimer cases.
- Port disconnect should remove child retimer devices in reverse child order without leaving NVMem registrations.
