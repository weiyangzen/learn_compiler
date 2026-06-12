# Research: sources/linux/drivers/usb/typec/ucsi/ucsi_ccg.c

## Purpose
This file implements a UCSI transport and firmware updater for Cypress CCGx Type-C controllers over I2C. It exposes the controller's UCSI data block to the common UCSI core, handles CCG interrupt and response queues, implements NVIDIA-specific alternate-mode workarounds, and can flash primary or secondary CCG firmware images.

## Important APIs and Data Structures
`struct ucsi_ccg` stores device/I2C/UCSI pointers, CCG device information, firmware versions, command flags and responses, port count, IRQ, firmware-update work, runtime-PM work, NVIDIA altmode remap tables, and a spinlock-protected `struct op_region` cache for CCI and MESSAGE_IN.

Important low-level helpers are `ccg_read()` and `ccg_write()`, which perform register-addressed I2C transfers with runtime PM. `ucsi_ccg_ops` supplies UCSI core operations. Firmware command structures include `struct ccg_cmd`, `struct ccg_resp`, `struct version_info`, and `struct fw_config_table`.

## Control Flow
Probe initializes state, reads an optional `firmware-name` to select supported NVIDIA firmware builds, starts the CCG UCSI control interface, reads firmware/device info, determines port count, creates the UCSI core, requests IRQ, registers UCSI, and enables runtime PM. IRQ handling reads the CCG interrupt register, fetches UCSI CCI, copies CCI and MESSAGE_IN into the op-region cache before clearing the interrupt, then calls `ucsi_notify_common()`.

Sync control serializes through `uc->lock`, applies multi-DP CAM command remapping when needed, calls `ucsi_sync_control_common()`, and postprocesses GET_CURRENT_CAM, GET_ALTERNATE_MODES, and GET_CAPABILITY for NVIDIA quirks. Firmware update work determines whether secondary, primary, or bootloader flashing is needed, unregisters UCSI, disables PM and IRQs, flashes `.cyacd` rows, validates firmware, resets and re-enables ports, then restarts UCSI.

## Dependencies
The file depends on I2C, firmware loading, hex parsing, runtime PM, ACPI/OF/I2C matching, PCI/platform headers, Type-C DP helpers, unaligned access helpers, interrupts, and the UCSI core.

## Integration Points
It matches OF compatible `cypress,cypd4226`, I2C ID `ccgx-ucsi`, and ACPI ID `AMDI0042`. It integrates with UCSI through `ucsi_create()` and with sysfs through a write-only `do_flash` attribute visible only when supported firmware build info is known.

## Risks
The firmware flashing path is high risk: malformed `.cyacd` lines, signed-image parsing, row writes, validation, port disable/enable, and reset sequencing can leave the controller unavailable. Interrupt handling must copy message data before clearing the CCG interrupt. NVIDIA altmode remapping changes CAM indices and must remain synchronized with the core's altmode arrays. Runtime-PM workaround manually schedules the ISR for old NVIDIA firmware.

## Test and Build Signals
Build requires `CONFIG_UCSI_CCG` and I2C support. Runtime signals include successful CCG UCSI start/stop/start initialization, valid firmware info reads, UCSI registration, connector events via IRQ, correct NVIDIA DP/VirtualLink altmode behavior, functional runtime resume on affected firmware, and controlled firmware update logs ending in validation and restart success.
