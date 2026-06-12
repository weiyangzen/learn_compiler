# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_vlan.h

## Purpose

This header defines STMMAC VLAN register offsets, bit fields, operation table declarations, and VLAN filter capacity helper declaration. It is the shared register map for VLAN handling code and MAC variants that select VLAN ops.

## Important APIs/data structures

Register offsets include `VLAN_TAG`, `VLAN_TAG_DATA`, `VLAN_HASH_TABLE`, `VLAN_INCL`, and `HW_FEATURE3`. Bit definitions cover VLAN hash/perfect matching, double VLAN, S-VLAN, tag inclusion, tag strip modes, filter table index/control, and feature-reported number of RX VLAN filters.

The header declares `dwmac_vlan_ops`, `dwxgmac210_vlan_ops`, `dwxlgmac2_vlan_ops`, and `stmmac_get_num_vlan()`.

## Control flow

No executable control flow is implemented here. The constants are used by `stmmac_vlan.c` to program VLAN filtering, stripping, insertion, and feature discovery. `FIELD_PREP()` macros encode strip-mode values.

## Dependencies

It includes Linux bitfield helpers and `dwxgmac2.h`, which provides XGMAC definitions needed by VLAN implementation users. It assumes `struct stmmac_vlan_ops` is available through the STMMAC include chain.

## Integration points

Hardware-interface setup can select one of the declared VLAN operation tables. Core VLAN add/delete/restore and RX/TX data paths use the selected callbacks to access hardware registers symbolized by this header.

## Risks

Bit definitions are hardware-specific. Applying the wrong ops table to a MAC generation could set unsupported bits or miss required XGMAC packet-filter state. `VLAN_TAG_CTRL_OFS_MASK` and related fields require callers to keep filter indexes within hardware limits.

## Test/build signals

Compile checks confirm VLAN implementation and MAC variant code agree on declarations. Runtime signals are indirect through VLAN filtering, tag stripping/insertion, and reported number of VLAN filter entries.
