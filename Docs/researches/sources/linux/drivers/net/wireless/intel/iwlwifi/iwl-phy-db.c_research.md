# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-phy-db.c

## Purpose
`iwl-phy-db.c` stores PHY configuration and calibration sections received from initialization firmware and sends them back to runtime firmware. It manages global calibration sections plus channel-group PAPD and TX power calibration data.

## Important APIs/Data Structures
- Public APIs: `iwl_phy_db_init()`, `iwl_phy_db_free()`, `iwl_phy_db_set_section()`, and `iwl_send_phy_db_data()`.
- `struct iwl_phy_db_entry` stores a section size and copied data buffer.
- `struct iwl_phy_db` owns CFG, non-channel calibration, PAPD group array, TXP group array, group counts, and transport pointer.
- `enum iwl_phy_db_section_type` maps firmware section ids.
- `struct iwl_phy_db_chg_txp` is parsed to map channel index ranges to TX power calibration groups.

## Control Flow
Initialization allocates an empty database and marks group counts as unknown. `iwl_phy_db_set_section()` validates RX packet length, decodes section type/length, lazily allocates PAPD/TXP arrays when the first channel-group notification arrives, replaces any old data, and stores a GFP_ATOMIC copy. `iwl_send_phy_db_data()` retrieves CFG and non-channel sections, sends each as `PHY_DB_CMD`, then iterates all stored PAPD and TXP channel groups and sends non-empty entries.

## Dependencies
The file depends on firmware calibration notification and command structures from included driver headers, `iwl_trans_send_cmd()`, RX packet helpers, and kernel allocation/string helpers.

## Integration Points
Initialization firmware feeds this database through RX notifications. Runtime firmware loading calls `iwl_send_phy_db_data()` to replay calibration. The transport command path sends the actual `PHY_DB_CMD` host commands.

## Risks
The code assumes firmware sends the largest channel-group index first so allocation size can be derived from the first notification. Out-of-order groups beyond the first allocated range fail. Missing CFG or non-channel sections cause runtime send failure. Channel mapping only accepts legacy 2.4/5 GHz channel ranges; invalid channels map to `0xff`.

## Test/Build Signals
Build validates calibration command structures and exported symbols. Runtime signals include debug logs for received/sent PHY DB sections, successful runtime firmware transition, and no errors such as "Cannot get Phy DB cfg section" or "Can't SEND phy_db section".
