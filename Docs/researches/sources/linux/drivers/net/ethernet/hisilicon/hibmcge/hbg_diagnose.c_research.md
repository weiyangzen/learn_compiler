# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_diagnose.c

## Purpose
Implements a hardware/BMC diagnostic push channel that sends IRQ counters, link status, and driver statistics through message registers when firmware requests them.

## Important APIs/Data Structures
Exports `hbg_diagnose_message_push`. Internal structures include `struct hbg_diagnose_message`, `struct hbg_push_stats_info`, and `struct hbg_push_irq_info`. Static mapping tables assign stable ids to IRQ masks and `struct hbg_stats` offsets.

## Control Flow
The service task calls `hbg_diagnose_message_push`. It skips during reset and only proceeds when `HBG_REG_PUSH_REQ_ADDR` equals 1. It pushes IRQ counts, link status, then stats. Each payload is chunked into up to 64 u32 words, written to message data registers, committed with a header opcode/status/data count, and polled until hardware clears status. The request register is cleared at the end.

## Dependencies
Depends on `hbg_common`, `hbg_ethtool` stats offset helpers, `hbg_hw` register operations, PHY link state, and `linux/iopoll.h`.

## Integration Points
Runs from `hbg_service_task`, reuses IRQ counters filled by `hbg_irq.c` and statistics maintained by TX/RX and ethtool updates, and communicates through the register map defined in `hbg_reg.h`.

## Risks
The code ignores the return value of `readl_poll_timeout` inside `hbg_push_msg_send` and derives status/response from the final header, so timeout diagnosis depends on hardware-written response bits. The data is cast between u64 and u32 arrays, making ABI endianness/width assumptions important.

## Test/Build Signals
Build requires stats offsets and message register masks. Runtime signals include firmware clearing the push request, no repeated push errors in logs, and BMC-side receipt of IRQ/link/stat ids matching the tables.
