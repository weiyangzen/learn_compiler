# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4vf/t4vf_defs.h

## Purpose

`t4vf_defs.h` defines the VF register map used by the Chelsio SR-IOV virtual-function driver. It gives VF-local base addresses for SGE, MPS, PL, CIM, and mailbox data regions, plus slice-to-module mapping constants that describe how PF hardware module registers are exposed inside the VF register window.

## Important APIs and Data Structures

- VF register bases include `T4VF_SGE_BASE_ADDR`, `T4VF_MPS_BASE_ADDR`, `T4VF_PL_BASE_ADDR`, `T4VF_MBDATA_BASE_ADDR`, `T6VF_MBDATA_BASE_ADDR`, and `T4VF_CIM_BASE_ADDR`.
- `T4VF_REGMAP_START` and `T4VF_REGMAP_SIZE` define the VF register aperture.
- `T4VF_MOD_MAP(module, index, first, last)` generates per-module constants for module index, first/last offsets, VF offset, base, and limit.
- Module-local VF register offsets include `SGE_VF_KDOORBELL`, `SGE_VF_GTS`, `MPS_VF_CTL`, `MPS_VF_STAT_RX_VF_ERR_FRAMES_H`, `PL_VF_WHOAMI`, `CIM_VF_EXT_MAILBOX_CTRL`, and `CIM_VF_EXT_MAILBOX_STATUS`.
- Mailbox data constants include `NUM_CIM_VF_MAILBOX_DATA_INSTANCES`, `T4VF_MBDATA_FIRST`, and `T4VF_MBDATA_LAST`.

## Control Flow

This file is declarative, but its constants directly shape hardware access. `t4vf_hw.c` uses the PL who-am-I register to determine readiness, CIM mailbox control/data offsets to issue firmware commands, and T4-versus-T6 mailbox data bases based on chip generation. `sge.c` uses SGE VF offsets for doorbells and ingress queue update operations. Compile-time validation checks that `T4VF_MBDATA_BASE_ADDR` matches the PF CIM mailbox data address convention.

## Dependencies

The header includes `../cxgb4/t4_regs.h` for PF register constants such as `CIM_PF_MAILBOX_DATA_A`. It depends on Chelsio hardware documentation encoded in the PF shared headers. All addresses and mapping limits are expressed in register offsets and, for map-table constants, 32-bit word units.

## Integration Points

- Included by VF hardware and SGE implementation files to translate VF-visible register offsets into `t4_read_reg()` and `t4_write_reg()` calls.
- Coordinates with PF firmware configuration of the slice-to-module map table; the VF code assumes the PF has exposed these module slices as described.
- Provides T6-specific mailbox data base selection used by mailbox command paths.

## Risks

- Any mismatch between these constants and PF-programmed VF register mapping will cause mailbox, SGE doorbell, or status accesses to hit the wrong region.
- The mailbox base convention is partially enforced at compile time for T4, but T6 base selection remains runtime/chip dependent.
- The generated map constants use word addressing while many call sites reason in byte offsets, so conversions must stay consistent.
- The trailing include guard comment names `__T4T4VF_DEFS_H__`, which is only a comment typo but can confuse readers.

## Test and Build Signals

Build signals include the compile-time mailbox-base assertion passing and successful compilation of `t4vf_hw.c` and `sge.c`. Runtime signals include `t4vf_wait_dev_ready()` reading a valid PL who-am-I value, mailbox commands completing through CIM VF mailbox registers, and SGE queue doorbells producing TX/RX progress.
