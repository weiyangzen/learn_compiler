# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nsp_eth.c

## Purpose
This file reads and writes the NSP Ethernet table. It translates firmware port entries into `struct nfp_eth_table`, computes port geometry/type, reads optional media link modes, and provides persistent port configuration helpers.

## Important APIs/Data Structures
Private definitions include `union eth_table_entry`, `enum nfp_eth_raw`, and rate mapping tables. Public APIs include `nfp_eth_read_ports()`, `__nfp_eth_read_ports()`, `nfp_eth_config_start()`, `nfp_eth_config_commit_end()`, `nfp_eth_config_cleanup_end()`, `nfp_eth_set_mod_enable()`, `nfp_eth_set_configured()`, `nfp_eth_set_idmode()`, `nfp_eth_set_fec()`, `nfp_eth_set_pauseparam()`, `__nfp_eth_set_aneg()`, `__nfp_eth_set_speed()`, and `__nfp_eth_set_split()`.

## Control Flow
Reads allocate the raw table, call `nfp_nsp_read_eth_table()`, count enabled lane entries, allocate a flexible `nfp_eth_table`, translate each entry, compute split-port geometry, derive ethtool port type, and optionally query media modes. Configuration starts by reading the raw table and storing it in NSP state, modifies fields/control bits, then commits with `nfp_nsp_write_eth_table()` if changed.

## Dependencies
It depends on NSP command APIs, Linux bitfield helpers, ethtool constants, Ethernet address definitions, and NFP CPP logging. ABI minor versions gate FEC, configured state, id mode, media, pause, and other features.

## Integration Points
PF and app code consume `nfp_eth_table` for physical port discovery and vNIC association. Ettool-like operations use configuration helpers to change port module enable, configured state, autoneg, speed, split, FEC, and pause settings.

## Risks
The raw table has fixed maximum size and firmware-dependent encoding. ABI gates must be honored to avoid unsupported persistent changes. Commit returns `1` for no changes, which callers must not treat as failure.

## Test/Build Signals
Runtime signals include port-table read failures, reported-count mismatch logs, duplicate subport warnings, unsupported operation errors for old ABI versions, and media read failures. Successful port enumeration is the key positive signal.
