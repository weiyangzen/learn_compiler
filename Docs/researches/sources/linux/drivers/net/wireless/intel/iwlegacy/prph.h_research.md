# Research: sources/linux/drivers/net/wireless/intel/iwlegacy/prph.h

## Purpose
This header defines iwlegacy internal peripheral register addresses and bit fields. It covers APMG power-management registers, the bootstrap state machine, bootstrap SRAM, 3945 scheduler registers, and 4965 TX scheduler registers plus associated SRAM data layouts.

## Important APIs/Data Structures
- Peripheral address range constants include `PRPH_BASE` and `PRPH_END`.
- APMG register constants include `APMG_CLK_CTRL_REG`, `APMG_CLK_EN_REG`, `APMG_CLK_DIS_REG`, `APMG_PS_CTRL_REG`, `APMG_PCIDEV_STT_REG`, `APMG_RFKILL_REG`, and voltage/power-source bit fields.
- Bootstrap state machine constants include `BSM_WR_CTRL_REG_BIT_START`, `BSM_WR_CTRL_REG_BIT_START_EN`, `BSM_DRAM_INST_LOAD`, `BSM_WR_CTRL_REG`, `BSM_DRAM_INST_PTR_REG`, `BSM_DRAM_INST_BYTECOUNT_REG`, `BSM_DRAM_DATA_PTR_REG`, `BSM_DRAM_DATA_BYTECOUNT_REG`, and `BSM_SRAM_LOWER_BOUND`.
- Scheduler constants include `SCD_WIN_SIZE`, `SCD_FRAME_LIMIT`, `IL49_SCD_SRAM_BASE_ADDR`, `IL49_SCD_DRAM_BASE_ADDR`, `IL49_SCD_TXFACT`, `IL49_SCD_QUEUE_WRPTR(x)`, `IL49_SCD_QUEUE_RDPTR(x)`, `IL49_SCD_QUEUECHAIN_SEL`, `IL49_SCD_QUEUE_STATUS_BITS(x)`, and queue-context/translation-table offsets.

## Control Flow
The header documents firmware bootstrap flow rather than implementing it. The host loads bootstrap instructions into BSM SRAM, points BSM DRAM registers at initialization firmware images, triggers BSM copy into instruction SRAM, starts the NIC, waits for initialize-alive, then points BSM at runtime images and waits for runtime alive. Scheduler setup occurs after alive, when the driver initializes queue contexts, byte-count tables, translation mappings, and status bits.

## Dependencies
- Accessed indirectly through HBUS peripheral register helpers defined around `HBUS_TARG_PRPH_*` in `csr.h` and inline helpers in `common.h`.
- Values are hardware-specific for iwlegacy 3945/4965 device generations and are consumed by firmware load, power management, and TX scheduler setup code.

## Integration Points
- Firmware loading integrates with `struct fw_desc` images and BSM DRAM pointer/count registers.
- Power management integrates through APMG clock, reset, power-source, PCIe L1, and RF-kill registers.
- TX queue and aggregation setup integrate through the 4965 SCD registers, context memory, byte-count DRAM base, queue status bits, and RA/TID translation table offsets.

## Risks
- Register offsets are device contracts; incorrect values can prevent firmware boot or corrupt scheduler SRAM.
- BSM setup order matters, especially the instruction byte-count/load trigger and alive notification sequencing.
- Scheduler-ACK mode requires consistent queue status, chain mode, window size, byte-count table, and RA/TID mapping; partial configuration can break aggregation or command queue operation.
- Peripheral access requires the MAC to be awake via CSR/HBUS access rules.

## Test/Build Signals
- Build signal is successful compilation of firmware-load and scheduler code using these constants.
- Runtime signals include successful initialization/runtime alive notifications, working command queue after scheduler setup, correct A-MPDU operation, and clean power-save wake/sleep transitions.
