# Research: sources/linux/drivers/net/ethernet/airoha/airoha_npu.c

## Purpose
`airoha_npu.c` implements the Airoha Network Processor Unit platform driver. It loads RV32 and data firmware, boots NPU cores, handles mailbox and watchdog interrupts, and exposes NPU operations used by Ethernet PPE offload and WLAN integration.

## Important APIs and Data Structures
The driver defines firmware names for EN7581, EN7581 plus MT7996, and AN7583 variants, with size caps for RV32 and data images. `struct airoha_npu_fw` and `struct airoha_npu_soc_data` bind compatible strings to firmware metadata.

Mailbox protocol data is represented by `struct ppe_mbox_data` and `struct wlan_mbox_data`. `ppe_mbox_data` carries PPE initialization, SRAM operations, and stats setup payloads. `wlan_mbox_data` carries WLAN set/get commands with a flexible payload.

The primary exported APIs are `airoha_npu_get()` and `airoha_npu_put()`, both exported GPL symbols. The probe routine fills `npu->ops` with PPE operations (`ppe_init`, `ppe_deinit`, `ppe_init_stats`, `ppe_flush_sram_entries`, `ppe_foe_commit_entry`) and WLAN operations (`wlan_init_reserved_memory`, `wlan_send_msg`, `wlan_get_msg`, queue address helpers, and IRQ helpers).

## Control Flow
Probe maps MMIO, allocates the NPU object, creates a no-lock regmap, resolves reserved memory, registers mailbox and watchdog IRQs, stores WLAN IRQ numbers, sets a 32-bit coherent DMA mask, loads firmware into reserved memory/SRAM, programs boot metadata, starts all NPU cores, queries firmware version, and stores driver data.

Message send flow in `airoha_npu_send_msg()` maps a payload for DMA, serializes access to mailbox core 0 with a spinlock, writes DMA address and size into mailbox registers, increments the queue control value, sets function and wait-response bits, polls for `MBOX_MSG_DONE`, checks the status field, unlocks, and unmaps DMA.

PPE setup flows construct `ppe_mbox_data` messages for hardware NAT init/deinit, SRAM reset/entry commits, and flow stats setup. WLAN setup sends reserved-memory physical addresses for named DT memory regions and then configures force-to-CPU behavior.

IRQ flow is split between mailbox and watchdog handlers. The mailbox IRQ clears interrupt status and acknowledges completion to the NPU. The watchdog IRQ clears the timer interrupt and schedules work; the work item reads PC/SP/LR registers and emits a devcoredump.

## Dependencies
This file depends on platform-device, OF, reserved-memory, firmware loading, regmap MMIO, DMA mapping, interrupts, workqueues, and devcoredump support. It also depends on `airoha_eth.h` for the NPU object shape and operation table expected by other Airoha networking code.

## Integration Points
`airoha_ppe.c` obtains an NPU through `airoha_npu_get()`, invokes `npu->ops.ppe_init()`, waits for FE/PPE registers to show firmware configuration, and later uses stats memory mapped by `ppe_init_stats()`. WLAN drivers can use the same NPU object to exchange mailbox messages and query NPU-side queue addresses and IRQ status. Device tree integration is required through `airoha,npu`, reserved-memory regions, optional `firmware-name`, and compatible strings.

## Risks
Mailbox communication currently hardcodes `core = 0` with a FIXME, so multi-core mailbox distribution is not implemented. The firmware loader returns `-EPROBE_DEFER` for missing firmware, which can delay dependent Ethernet/PPE setup. Physical addresses are stored in 32-bit fields, so the 32-bit coherent mask and reserved-memory placement matter. Watchdog coredumps are minimal and only include three debug registers. The EN7581 MT7996 firmware names are declared as module firmware but not directly selected by `of_match` data unless supplied through DT `firmware-name`.

## Test and Build Signals
Build signals include successful compilation with platform, regmap, firmware, and reserved-memory APIs. Runtime signals include firmware request success, boot register programming, an informational NPU firmware version, mailbox command success for PPE init/stats, devcoredump creation on watchdog IRQ, and correct deferred probing when firmware or phandles are not ready.
