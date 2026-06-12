# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/sdio_mcu.c

## Purpose
`sdio_mcu.c` implements MT7663 SDIO-specific MCU messaging, firmware ownership, and scheduler initialization. It adapts common MT7615 firmware message formatting to the SDIO queue transport and installs PM ownership callbacks for SDIO.

## Important APIs/Data Structures
- `mt7663s_mcu_init_sched()` reads PSE/PLE quota and TXD word-count registers into `dev->mt76.sdio.sched`.
- `mt7663s_mcu_send_message()` fills an MCU command descriptor and queues the skb on the WM MCU queue.
- `__mt7663s_mcu_drv_pmctrl()` clears firmware ownership through `WHLPCR_FW_OWN_REQ_CLR` and polls for driver ownership.
- `mt7663s_mcu_drv_pmctrl()` wraps driver ownership in the PM mutex.
- `mt7663s_mcu_fw_pmctrl()` requests firmware ownership through `WHLPCR_FW_OWN_REQ_SET`, updates PM accounting, and respects `mt76_connac_skip_fw_pmctrl()`.
- `mt7663s_mcu_init()` installs SDIO MCU ops, restarts firmware if already ready, loads firmware, installs high-level MCU PM callbacks, initializes scheduler quotas, and marks MCU running.

## Control Flow
MCU init first forces driver ownership. It installs low-level `mt76_mcu_ops` with SDIO headroom/tailroom and send/parse callbacks. If firmware N9 readiness is already set, it restarts the MCU and waits for readiness to clear. It loads firmware through `__mt7663_load_firmware()`, copies and patches high-level `mt7615_mcu_ops` with SDIO PM ownership callbacks, initializes SDIO scheduling quotas from hardware registers, and sets `MT76_STATE_MCU_RUNNING`.

Driver PM control and firmware PM control both claim the SDIO host, write `MCR_WHLPCR`, poll ownership bits with a one-second timeout, update PM state and awake/doze accounting, and release the host.

## Dependencies
- Includes Linux SDIO/MMC APIs, `../sdio.h`, `mt7615.h`, `mac.h`, `mcu.h`, and `regs.h`.
- Uses common MCU helpers `mt7615_mcu_fill_msg()`, `mt7615_mcu_parse_response()`, `mt7615_mcu_restart()`, and `__mt7663_load_firmware()`.
- Uses Connac register MCU accessors `mt76_connac_mcu_reg_rr` and `mt76_connac_mcu_reg_wr`.

## Integration Points
- Called by `mt7663s_init_work()` in `sdio.c`.
- The installed PM callbacks are invoked through `mt7615_mcu_set_drv_ctrl()` and `mt7615_mcu_set_fw_ctrl()`.
- Scheduler fields are consumed by the generic mt76 SDIO TX scheduler.
- Firmware loading uses MT7663 firmware names declared in `mt7615.h` and module firmware declarations in `sdio.c`.

## Risks
- Ownership polling timeout leaves the device inaccessible and can block subsequent firmware load or traffic.
- PM accounting depends on correct state-bit transitions; clearing `MT76_STATE_PM` at the wrong time can race TX/RX workers.
- `devm_kmemdup(dev->mcu_ops, sizeof(*mcu_ops))` assumes `dev->mcu_ops` was populated by firmware loading before patching ownership callbacks.
- Scheduler quota values are read from hardware and trusted; wrong register definitions can produce queue starvation.

## Test/Build Signals
- Firmware load should set `MT76_STATE_MCU_RUNNING` and allow `mt7615_init_work()` to proceed.
- SDIO suspend/resume should exercise both ownership callbacks.
- MCU command tests should verify messages reach the WM queue and responses parse through the common parser.
