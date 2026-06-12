# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/debugfs.c

## Purpose
This file creates MT7601U debugfs entries for raw register access and diagnostic statistics such as AMPDU counters and parsed EEPROM parameters.

## Important APIs/Data Structures
Important functions are `mt7601u_init_debugfs`, `mt7601u_ampdu_stat_show`, and `mt7601u_eeprom_param_show`. It exposes `temperature`, `temp_mode`, `regidx`, `regval`, `ampdu_stat`, and `eeprom_param`. It reads `dev->stats`, `dev->ee`, `dev->debugfs_reg`, and `dev->avg_ampdu_len`.

## Control Flow
Initialization creates a `mt7601u` directory under the wiphy debugfs directory, then registers simple scalar files and seq_file-backed statistic files. Register writes set the selected debug register value; register reads return the current selected register content.

## Dependencies
Dependencies include Linux debugfs/seq_file helpers, MT7601U register accessors, and EEPROM data structures.

## Integration Points
`mt7601u_register_device` calls this after successful mac80211 registration. The MAC work path updates counters that debugfs displays.

## Risks
Debugfs register access can alter hardware state if misused. EEPROM output assumes `dev->ee` has been initialized. Statistics are read without heavy locking, so values are diagnostic rather than transactional.

## Test/Build Signals
Runtime signals include `/sys/kernel/debug/ieee80211/.../mt7601u/` entries appearing, readable stats, and functional `regidx`/`regval` register access.
