# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc4_debugfs.c

## Purpose
This file implements ENETC4 debugfs reporting for MAC filter state. It creates a per-netdevice debugfs directory with a `mac_filter` file that exposes promiscuous mode bits, per-SI MAC hash filter registers, and optional MAC address filter table entries.

## Important APIs/data structures
The externally visible functions are `enetc_create_debugfs()` and `enetc_remove_debugfs()`. Internally, `enetc_mac_filter_show()` is the seq_file show callback generated through `DEFINE_SHOW_ATTRIBUTE(enetc_mac_filter)`, and `enetc_show_si_mac_hash_filter()` prints unicast and multicast hash filter register pairs.

Important structures are `struct enetc_si`, `struct enetc_hw`, `struct enetc_pf`, and `struct maft_entry_data`. Register macros from `enetc4_hw.h` include `ENETC4_PSIPMMR`, `PSIPMMR_SI_MAC_UP()`, `PSIPMMR_SI_MAC_MP()`, `ENETC4_PSIUMHFR0/1()`, and `ENETC4_PSIMMHFR0/1()`.

## Control flow
`enetc_create_debugfs()` creates a root directory named after the netdevice and stores it in `si->debugfs_root`, then creates the read-only `mac_filter` file. When read, `enetc_mac_filter_show()` derives the PF private data from `enetc_si_priv()`, computes the number of station interfaces as `num_vsi + 1`, reads the promiscuous mode register, prints unicast and multicast promiscuous state for every SI, prints hash filter registers for every SI, and, if `pf->num_mfe` is nonzero, queries each MAC address filter table entry with `ntmp_maft_query_entry()` and prints the MAC and SI bitmap. Removal calls `debugfs_remove()` and clears the stored root pointer.

## Dependencies
The file depends on debugfs, seq_file, string choice helpers, `enetc_pf.h`, and `enetc4_debugfs.h`. It also depends on NTMP MAFT query support through `ntmp_maft_query_entry()` and on ENETC4 port register access through `enetc_port_rd()`.

## Integration points
The Makefile builds this file into `nxp-enetc4.o` only when `CONFIG_DEBUG_FS` is enabled. `enetc4_debugfs.h` provides the declarations or no-op stubs so PF code can call create/remove unconditionally.

## Risks
The debugfs read path returns the first NTMP query error, which can abort file output midway. It assumes PF private data is present and that `num_vsi + 1` matches valid SI register windows. `debugfs_remove()` removes only the stored dentry; if children grow later, recursive removal may be more robust.

## Test/build signals
Build signals require `CONFIG_NXP_ENETC4=y/m` with `CONFIG_DEBUG_FS=y`. Runtime signals are creation and removal of `/sys/kernel/debug/<netdev>/mac_filter`, readable output for promiscuous and hash registers, and successful MAFT entry display when `pf->num_mfe` is nonzero.
