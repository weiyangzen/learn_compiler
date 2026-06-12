# Research: sources/linux/drivers/net/wireless/intel/iwlegacy/csr.h

## Purpose
This header defines iwlegacy PCI memory-mapped control/status registers and host-bus access registers. It documents which registers can be accessed directly as CSR registers and which HBUS registers require waking/grabbing the NIC before internal memory or peripheral access.

## Important APIs/Data Structures
- CSR register offsets include `CSR_HW_IF_CONFIG_REG`, `CSR_INT`, `CSR_INT_MASK`, `CSR_FH_INT_STATUS`, `CSR_RESET`, `CSR_GP_CNTRL`, `CSR_HW_REV`, `CSR_EEPROM_REG`, `CSR_UCODE_DRV_GP1`, `CSR_LED_REG`, `CSR_DRAM_INT_TBL_REG`, and `CSR_ANA_PLL_CFG`.
- Interrupt masks include `CSR_INT_BIT_FH_RX`, `CSR_INT_BIT_HW_ERR`, `CSR_INT_BIT_FH_TX`, `CSR_INT_BIT_SCD`, `CSR_INT_BIT_SW_ERR`, `CSR_INT_BIT_RF_KILL`, `CSR_INT_BIT_CT_KILL`, `CSR_INT_BIT_SW_RX`, `CSR_INT_BIT_WAKEUP`, and `CSR_INT_BIT_ALIVE`.
- Flow-handler interrupt masks distinguish 3945 and 4965 paths through `CSR39_FH_INT_RX_MASK`, `CSR39_FH_INT_TX_MASK`, `CSR49_FH_INT_RX_MASK`, and `CSR49_FH_INT_TX_MASK`.
- Power and access bits include `CSR_GP_CNTRL_REG_FLAG_MAC_CLOCK_READY`, `CSR_GP_CNTRL_REG_FLAG_INIT_DONE`, `CSR_GP_CNTRL_REG_FLAG_MAC_ACCESS_REQ`, `CSR_GP_CNTRL_REG_FLAG_GOING_TO_SLEEP`, and `CSR_GP_CNTRL_REG_FLAG_HW_RF_KILL_SW`.
- HBUS registers include `HBUS_TARG_MEM_RADDR`, `HBUS_TARG_MEM_WADDR`, `HBUS_TARG_MEM_WDAT`, `HBUS_TARG_MEM_RDAT`, `HBUS_TARG_PRPH_WADDR`, `HBUS_TARG_PRPH_RADDR`, `HBUS_TARG_PRPH_WDAT`, `HBUS_TARG_PRPH_RDAT`, and `HBUS_TARG_WRPTR`.

## Control Flow
There is no executable control flow, but the file describes the access sequence. CSR registers can be read/written through low-level PCI MMIO helpers without requesting MAC access. HBUS target memory and peripheral accesses require the driver to request MAC access through `CSR_GP_CNTRL`, wait until the MAC clock is ready and not going to sleep, then use address/data pairs for memory or peripheral transfers.

## Dependencies
- Consumed by iwlegacy common register helpers in `common.h` and hardware-specific code that manipulates interrupts, reset, EEPROM reads, LEDs, power, and firmware mailboxes.
- Uses no external declarations beyond preprocessor constants, but its values are tied to device hardware/firmware register maps.

## Integration Points
- Interrupt handling uses `CSR_INT`, `CSR_INT_MASK`, and FH masks to acknowledge and classify device events.
- EEPROM code uses `CSR_EEPROM_REG` and `CSR_EEPROM_GP` masks to validate and read NVM contents.
- Power management and RF-kill paths use `CSR_GP_CNTRL` and `CSR_UCODE_DRV_GP1` bits to coordinate host, hardware switch, firmware sleep, command blocking, and CT-kill exit.
- SRAM/debug/scheduler access uses HBUS target memory and peripheral register windows.

## Risks
- Mixing direct CSR access with HBUS/peripheral access semantics can touch internal resources while the MAC is asleep.
- Interrupt mask mistakes can drop RX/TX completions or leave hardware/software error interrupts unacknowledged.
- Register constants encode hardware generations; using a 3945 mask on a 4965 path, or vice versa, can misclassify FH interrupts.
- EEPROM and mailbox bit definitions are used during low-level initialization and kill/sleep transitions, where failures can prevent firmware startup or recovery.

## Test/Build Signals
- Build signal comes from compiling iwlegacy files that include `csr.h`; missing or renamed constants surface as compile errors.
- Runtime signals include successful EEPROM reads, firmware alive interrupts, enabled/disabled interrupt transitions, working RF-kill notification, and successful SRAM/peripheral debug reads through HBUS helpers.
