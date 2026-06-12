# Research: sources/linux/drivers/net/wireless/ti/wlcore/conf.h

## Purpose
`conf.h` defines wlcore runtime configuration data loaded from the wlcore configuration file and consumed by ACX/command initialization. It centralizes rate masks, retry policies, RX/TX thresholds, power-save behavior, scan timing, HT/BA settings, memory allocation, coexistence, firmware logging, rate management, hangover, and recovery policy.

## Important APIs and Data Structures
- Rate bitmasks and indexes define firmware-visible legacy, OFDM, CCK, HT MCS, and MIMO rates, including `CONF_TX_ENABLED_RATES`, `CONF_TX_CCK_RATES`, `CONF_TX_OFDM_RATES`, `CONF_TX_MCS_RATES`, and `CONF_TX_MIMO_RATES`.
- Core config structs include `conf_sg_settings`, `conf_rx_settings`, `conf_tx_settings`, `conf_conn_settings`, `conf_scan_settings`, `conf_sched_scan_settings`, `conf_ht_setting`, `conf_memory_settings`, `conf_fwlog`, `conf_rate_policy_settings`, `conf_hangover_settings`, and `conf_recovery_settings`.
- `struct wlcore_conf` aggregates all subconfiguration blocks.
- `struct wlcore_conf_header` and `struct wlcore_conf_file` define the persisted config file envelope with magic, version, checksum, common core config, and driver-private trailing data.
- `WLCORE_CONF_VERSION`, `WLCORE_CONF_MASK`, and `WLCORE_CONF_SIZE` define compatibility and sizing.

## Control Flow
This header has no executable control flow. Runtime flow begins when wlcore loads a config file into `wl->conf`; initialization and debugfs code then read or mutate these fields before issuing ACX commands or firmware commands. For example, `init.c` pulls TX AC/TID counts, RX interrupt thresholds, scan timings, AP aging, PS settings, and firmware logger settings from `wl->conf`.

## Dependencies
The definitions depend on kernel integer/endian types and `BIT()`. Consumers include ACX configuration code, command role setup, debugfs tunables, initialization, TX rate selection, event handling, and power-save code.

## Integration Points
`cmd.c` uses TX rates, AP aging, template retry limits, firmware logger settings, connection thresholds, and max TX retries. `debugfs.c` exposes writable knobs for RX interrupt thresholds, dynamic/forced PS, split scan timeout, DTIM/beacon intervals, RX streaming, sleep auth, and firmware logger output. `init.c` applies the config to firmware through ACX and command helpers during global and per-VIF initialization.

## Risks
The structures are packed and versioned, so changes affect on-disk or firmware-facing configuration compatibility. Some fields have documented ranges but no local enforcement in this header; validation relies on config generation, debugfs write handlers, and ACX command behavior. Rate mask constants embody firmware limitations, such as the dropped 22 Mbps rate due to a 12-rate cap. Mismatched `tid_conf_count` and `ac_conf_count` causes a `BUG_ON()` in VIF initialization.

## Test and Build Signals
Compile-time signals are successful inclusion by wlcore command, ACX, debugfs, and init code. Runtime/build validation should include config file version/checksum acceptance, hardware initialization completing ACX setup, debugfs writes respecting documented ranges, AP/STA rate policies being applied, and firmware logger settings matching expected output behavior.
