# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_ethtool.c

## Purpose

This file exposes qlcnic device diagnostics and configuration through Linux ethtool operations. It reports driver/firmware info, register dumps, EEPROM, link settings, ring and channel sizing, pause parameters, wake-on-LAN, self-tests, statistics, interrupt coalescing, LED identify, message level, and firmware dump controls.

## Important APIs/Data Structures

- `const struct ethtool_ops qlcnic_ethtool_ops`, `qlcnic_sriov_vf_ethtool_ops`, and `qlcnic_ethtool_failed_ops` are the exported ethtool operation tables for normal PF/default use, SR-IOV VF use, and failed-device minimal use.
- `struct qlcnic_stats` plus `qlcnic_gstrings_stats`, queue stat strings, 83xx TX/RX/MAC strings, eSwitch strings, and test strings define statistic/test names and adapter field offsets.
- Link APIs include `qlcnic_get_link_ksettings()`, `qlcnic_set_link_ksettings()`, and 82xx-specific `qlcnic_82xx_get_link_ksettings()`, with 83xx delegated to 83xx helpers.
- Diagnostic APIs include register dump helpers, `qlcnic_diag_test()`, `qlcnic_irq_test()`, `qlcnic_loopback_test()`, `qlcnic_do_lb_test()`, `qlcnic_reg_test()`, and `qlcnic_eeprom_test()`.
- Firmware dump APIs include `qlcnic_enable_fw_dump_state()`, `qlcnic_check_fw_dump_state()`, `qlcnic_get_dump_flag()`, `qlcnic_get_dump_data()`, `qlcnic_set_dump_mask()`, and `qlcnic_set_dump()`.

## Control Flow

- Driver info reads firmware version registers and fills ethtool driver, version, and PCI bus strings.
- Link settings dispatch by chip generation. 82xx reads port type, board type, optional module type, link event state, and speed registers; 83xx uses helper functions outside this file. Set-link validates GBE-only support, updates firmware or 83xx port settings, caches requested link state, and restarts the netdev if running.
- Register dumps start with a metadata marker/version, append generation-specific diagnostic registers, then, only when the device is up, append TX/RDS/SDS ring producer/consumer/interrupt state.
- Ring parameter changes clamp descriptor counts to min/max, round to power of two, update adapter counts, and reset context. Channel changes require MSI-X, validate RX/TX counts against max rings, validate rings, set RSS/TSS flags, and rebuild ring setup.
- Self-test always runs register and link tests, then offline mode adds interrupt, internal loopback, optional external loopback, and EEPROM/flash tests. 83xx-specific tests are delegated to 83xx helpers.
- Stats collection first emits per-TX-ring counters, then adapter counters via stored offsets. 83xx stats are delegated to `qlcnic_83xx_get_stats()` when link is up; 82xx reads MAC stats and optional eSwitch port stats through firmware mailbox helpers.
- Dump controls can force firmware dumps/resets, enable or disable dump state, set capture masks, report dump availability, and extract captured dump data while clearing the stored buffer.

## Dependencies

- Includes kernel ethtool, PCI, IO, delay, netdevice, and types headers plus `qlcnic.h`.
- Relies on qlcnic chip-generation helpers, register access macros, firmware mailbox helpers from the context layer, 83xx ethtool/helper functions, diagnostic resource allocation/freeing, ring setup/reset helpers, loopback mode helpers, receive diagnostic processing, and firmware dump storage helpers.
- Uses ethtool conversion helpers for legacy link-mode masks and ethtool string helpers for stat/test names.
- Uses constants from `qlcnic_hdr.h` for CRB/register addresses, link states, port modes, WOL config, NIU pause bits, and firmware-dump/reset keys.

## Integration Points

- The netdev setup path selects one of this file's operation tables to expose ethtool functionality depending on PF/VF/failure state.
- Ettool ring/channel setters integrate with runtime queue allocation by calling `qlcnic_reset_context()`, `qlcnic_validate_rings()`, and `qlcnic_setup_rings()`.
- Statistics and register dumps integrate with firmware mailbox helpers in `qlcnic_ctx.c` and generation-specific 83xx helpers.
- Firmware dump commands integrate with IDC reset flow through `qlcnic_dev_request_reset()` and generation-specific dump enablement via 84xx IDC bits or `fw_dump->enable`.
- LED and loopback tests temporarily allocate diagnostic resources when the device is down and serialize through state bits such as `__QLCNIC_RESETTING` and `__QLCNIC_LED_ENABLE`.

## Risks

- Ettool stat string count and data-fill order must remain aligned. Adding/removing strings without changing collection logic will mislabel counters.
- Several operations restart or reset device context. Ring/channel/link changes and offline tests can disrupt traffic and must preserve original ring counts on exit.
- Loopback testing transmits real diagnostic packets and waits on firmware/link-loopback state; unsupported firmware, non-privileged functions, or missing external loopback cable change expected results.
- Firmware dump extraction frees the stored dump buffer after copying, so repeated reads without a new dump report no data.
- 83xx EEPROM reads return success without data from `qlcnic_get_eeprom()`, while flash testing for 83xx is handled by self-test; callers should not assume EEPROM byte reads are meaningful on 83xx.

## Test/Build Signals

- Build signal: `ethtool_ops` initializers must match the kernel ethtool API, including coalesce params and link-ksettings callbacks.
- Runtime query signal: `ethtool -i`, `-k`-adjacent link settings, `-g`, `-l`, `-S`, `-d`, and `--show-eee`-unrelated paths should return generation-appropriate data without unsupported callbacks crashing.
- Runtime config signal: ring and channel changes should log allocated SDS/TX rings and survive context reset.
- Diagnostic signal: offline self-test fills six test slots and sets `ETH_TEST_FL_FAILED` for nonzero subtest results.
- Dump signal: enabling/disabling dump, forcing reset/dump, setting known masks, and extracting dump data should update ethtool dump flags and clear captured data after extraction.
