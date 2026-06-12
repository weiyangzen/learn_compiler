# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_mac.c

## Purpose

This file implements the FBNIC ASIC MAC operations: low-level hardware register initialization, link-state handling, pause and pause-storm protection, MAC/PCS/FEC statistics collection, and firmware-backed sensor reads. It binds those operations into the `fbnic_mac_asic` function table installed by `fbnic_mac_init()`.

## Important APIs/Data Structures

- `fbnic_mac_init(struct fbnic_dev *fbd)` selects `fbnic_mac_asic` and runs the register initialization path.
- `fbnic_mac_get_fw_settings()` converts firmware link mode and FEC capability fields into driver `FBNIC_AUI_*` and `FBNIC_FEC_*` values.
- `fbnic_mac_ps_protect_to_config()`, `fbnic_mac_ps_protect_handler()`, and `fbnic_mac_check_tx_pause()` expose pause-storm control to ethtool/devlink-facing code.
- `fbnic_mac_asic` supplies callbacks for init, link event polling, link up/down, stats collection, and `get_sensor`.
- Internal helpers program AXI, queue manager, RXB FIFO thresholds, TXB queues, command configuration, PCS status, and statistic counters using `rd32()`, `wr32()`, `FIELD_PREP()`, and CSR constants from `fbnic_csr.h`.

## Control Flow

Probe calls `fbnic_mac_init()`, which sets the MAC vtable and runs `fbnic_mac_init_regs()`. That path configures AXI read request and payload sizes, queue-manager defaults, RXB FIFO layout and thresholds, and TXB queue/calendar/LSO behavior.

Phylink uses `prepare`, `get_link`, `link_down`, and `link_up` callbacks. Link detection clears stale PCS status, checks lane-lock bits according to AUI/FEC, then gates link-up reporting through the PMD training state machine. Link up enables pause/drop protection and clears MAC resets before enabling TX/RX; link down asserts MAC-side resets and disables pause.

Stats callers use the vtable to snapshot hardware counters. Normal 32/64-bit MAC counters are delta-tracked, while PCS/RS-FEC counters are accumulated as read-clear 16-bit register pairs.

## Dependencies

The file depends on `fbnic.h` for device state, CSR accessors, stats structures, firmware mailbox helpers, and hardware constants. It depends on `fbnic_mac.h` for exported enums and callback types, and `fbnic_netdev.h` for `struct fbnic_net` access when deriving FEC behavior from netdev-private state. It also uses kernel bitfield helpers and TCP flag constants for LSO register setup.

## Integration Points

- PCI probe and PM resume initialize or reinitialize the MAC through `fbnic_mac_init()` or `fbd->mac->init_regs()`.
- Phylink calls the MAC vtable for link preparation, finish, and up/down transitions.
- Service work calls `fbnic_mac_ps_protect_handler()` when TX pause and pause-storm timeout are enabled.
- HWMON or ethtool-style sensor paths can call `get_sensor`, which sends a firmware TSENE read request.
- Statistics code outside this file pulls MAC, PCS, FEC, pause, control, and RMON counters through the vtable.

## Risks

- Register programming is highly order-sensitive. RXB/TXB FIFO, calendar, DWRR, and pause threshold values are magic hardware policy and can break traffic if changed casually.
- The PMD training gate uses jiffies and memory barriers; incorrect state transitions can suppress link-up notifications or report link too early.
- Pause-storm timeout conversion uses 10 us units and hardware field limits; invalid conversions can silently weaken pause protection if not checked.
- Sensor reads rely on firmware mailbox completion and timeout handling, so mailbox failures surface as MAC sensor failures.

## Test/Build Signals

- Build coverage must include this driver with the FBNIC source set so CSR field names and stats structures compile.
- Useful runtime signals are successful probe MAC initialization, phylink carrier transitions after the training delay, stable ethtool stats deltas, and no pause-storm interrupt flood.
- Sensor paths should be exercised with firmware present and absent/erroring to verify `-ENOMEM`, `-EINVAL`, `-ETIMEDOUT`, and firmware result handling.
