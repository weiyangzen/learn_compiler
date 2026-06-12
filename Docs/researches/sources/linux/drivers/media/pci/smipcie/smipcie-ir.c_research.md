# Research: sources/linux/drivers/media/pci/smipcie/smipcie-ir.c

## Purpose
This file implements raw infrared receiver support for SMI PCIe cards. It configures IR sampling registers, converts device pulse/space samples to `ir_raw_event` records, registers an `rc_dev`, and handles IR interrupt bits.

## Important APIs/data structures
- `smi_ir_init()` allocates and registers an `RC_DRIVER_IR_RAW` device.
- `smi_ir_start()` programs idle/sample timing, enables the IR engine, and enables IR interrupts.
- `smi_ir_irq()` handles `IR_X_INT` by disabling, clearing, decoding, and re-enabling the IR interrupt.
- `smi_ir_exit()` unregisters and frees the RC device and stops hardware.
- `smi_raw_process()` and `smi_ir_decode()` translate the device FIFO format into rc-core raw events.

## Control flow
Probe calls `smi_ir_init()` before IRQ registration and `smi_ir_start()` after `request_irq()`. On IR interrupt, the main IRQ handler calls `smi_ir_irq()`. The decoder reads `IR_Init_Reg`, checks `rbIRVld`, reads `IR_Data_Cnt`, pulls 32-bit chunks from `IR_DATA_BUFFER_BASE`, expands them into bytes, and sends pulse/space durations to rc-core. A high-idle condition emits a long space event. It then acknowledges validity and calls `ir_raw_event_handle()`.

## Dependencies
The file depends on `smipcie.h` for register offsets, bit masks, `struct smi_rc`, and MMIO macros. It uses rc-core APIs, PCI identity fields, and board `rc_map` names from `struct smi_cfg_info`.

## Integration points
`smipcie-main.c` calls the init/start/exit functions and includes IR handling in the shared MSI interrupt handler. The registered RC device appears under the PCI device and uses board-specific keymaps such as `RC_MAP_DVBSKY` or `RC_MAP_TT_1500`.

## Risks
`smi_ir_exit()` calls `rc_unregister_device()` and then `rc_free_device()`; rc-core ownership expectations must match this pattern. The IR data buffer is fixed at 256 bytes, and `ir_count` comes from hardware without an explicit upper clamp. Interrupt handling decodes in hard IRQ context rather than deferring work, so long IR payloads can increase IRQ latency.

## Test/build signals
Build requires `RC_CORE`. Runtime success includes an input/rc device named `IR (<card name>)`, accepted raw IR events, and no IRQ storms. Tests should press remote keys and verify decoded scancodes through rc-core tools while DVB DMA interrupts are also active.
