# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-buttress.c

## Purpose
This file manages IPU6 buttress hardware: power gating, interrupt dispatch, secure-mode CSE IPC, firmware authentication, firmware image mapping, timestamp counter synchronization, and register restoration.

## Important APIs/data structures
Public APIs include `ipu6_buttress_ipc_reset()`, `ipu6_buttress_power()`, `ipu6_buttress_get_secure_mode()`, `ipu6_buttress_auth_done()`, `ipu6_buttress_reset_authentication()`, `ipu6_buttress_map_fw_image()`, `ipu6_buttress_unmap_fw_image()`, `ipu6_buttress_authenticate()`, `ipu6_buttress_start_tsc_sync()`, `ipu6_buttress_tsc_read()`, `ipu6_buttress_tsc_ticks_to_ns()`, `ipu6_buttress_restore()`, `ipu6_buttress_init()`, and `ipu6_buttress_exit()`. It uses `struct ipu6_buttress`, `struct ipu6_buttress_ipc`, `struct ipu6_ipc_buttress_bulk_msg`, and buttress register macros from platform headers.

## Control flow
Initialization creates mutexes/completions, initializes CSE IPC register offsets and NACK masks, detects secure mode, caches WDT, enables buttress IRQs, derives reference clock, and retries the CSE IPC reset protocol. Runtime power writes frequency/QoS control values and polls power status bits. The top-half ISR claims active runtime PM, clears and dispatches ISYS/PSYS interrupts, handles CSE IPC receive and send-complete events, logs buttress faults, disables child IRQ lines that require threaded handling, and the threaded ISR invokes child threaded handlers before re-enabling IRQs. Firmware authentication maps package-directory address registers, sends BOOT_LOAD and AUTH_RUN IPC commands to CSE, polls security state, and verifies bootloader magic. TSC sync sends a fabric command and retries with soft resets on timeout.

## Dependencies
It depends on Linux completions, delays, firmware, DMA mapping, iopoll, PCI, PM runtime, scatterlists, vmalloc/page helpers, and the local IPU6 bus, DMA, and platform buttress register headers.

## Integration points
The IPU6 bus PM domain calls `ipu6_buttress_power()`. PCI-level IRQ handling calls `ipu6_buttress_isr()` and `ipu6_buttress_isr_threaded()`, which dispatch to auxiliary child drivers. Firmware load paths use `ipu6_buttress_map_fw_image()` and `ipu6_buttress_authenticate()`. ISYS/PSYS code can use TSC helpers for hardware timestamps.

## Risks
CSE IPC is timeout-heavy and secure-mode dependent; incorrect state-machine handling can leave authentication stuck. Interrupt dispatch calls child ISRs before checking the corresponding status bit, relying on child handlers to tolerate spurious calls. Firmware image mapping crosses firmware memory, PCI DMA, and IPU6 MMU mappings, so unmap order must match map order. Power transitions are serialized by mutexes but depend on accurate `ipu6_buttress_ctrl` masks.

## Test/build signals
Build signals are successful linkage with IPU6 DMA and platform register definitions. Runtime signals include successful buttress init, no IPC reset timeout, child device runtime power transitions, firmware authentication completion in secure mode, clean ISR dispatch, and successful TSC sync.
