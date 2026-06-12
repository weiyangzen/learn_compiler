# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_hw_comm.h

## Purpose
Declares common hardware/firmware command helpers used across initialization, interrupt moderation, queue context setup, flush/reset, and firmware information paths.

## Important APIs/Data Structures
`struct hinic3_interrupt_info` contains LLI, pending limit, coalescing timer, resend timer, and MSI-X index fields. Public APIs include direct and read-modify-write interrupt configuration, function reset, common feature get/set, global attributes, service-used state, DMA attribute table updates, WQ page size, CMDQ depth, RX/TX flush, BDF context, time sync, root context set/clean, and management firmware version query. `HINIC3_WQ_PAGE_SIZE_ORDER` defines the default WQ page size order used by `hinic3_hwdev.c`.

## Control Flow
Callers use these helpers after mailbox initialization. Some helpers are one-shot command wrappers, while interrupt configuration can preserve existing LLI/coalescing fields by first querying current settings.

## Dependencies
Includes `hinic3_hw_intf.h` for management ABI structs and forward-declares `hinic3_hwdev`. Implementations depend on mailbox and HWIF state.

## Integration Points
Used by hardware-device setup, event queue and queue-pair interrupt setup, netdev open/close, NIC probe/reset, ethtool firmware version reporting, and PCI teardown.

## Risks
The header exposes firmware ABI operations as generic helpers; callers must only invoke them after `hwdev->mbox` and `chip_present_flag` are valid. Interrupt moderation fields are small integers, so callers must clamp values before passing them.

## Test/Build Signals
Builds validate function prototypes against callers. Runtime signals include successful probe, ethtool firmware version, open/close, interrupt moderation changes, and clean unload.
