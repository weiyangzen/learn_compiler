# Research: sources/linux/drivers/usb/gadget/legacy/g_ffs.c

## Purpose
This file implements the legacy FunctionFS composite gadget `g_ffs`. It waits for one or more userspace FunctionFS endpoints to become ready, then registers a composite gadget that may combine FunctionFS functions with optional ECM or RNDIS Ethernet functions.

## Important APIs and Data Structures
Key state includes `gfs_dev_desc`, `func_names`, `func_num`, `gfs_configurations`, `missing_funcs`, `gfs_registered`, `gfs_single_func`, `fi_ffs`, and the two-dimensional `f_ffs` function array. Main callbacks are `gfs_init()`, `gfs_exit()`, `functionfs_ready_callback()`, `functionfs_closed_callback()`, `gfs_bind()`, `gfs_unbind()`, `gfs_do_config()`, `eth_bind_config()`, and `bind_rndis_config()`.

## Control Flow
Module init allocates FunctionFS instances, names them or marks a single device, installs ready/closed/acquire/release callbacks, and waits. Each ready callback decrements `missing_funcs`; when all are ready, it probes the composite driver. Bind sets up optional Ethernet/RNDIS function instances and network parameters, assigns strings, creates OTG descriptors, and registers each configured composition. `gfs_do_config()` adds any Ethernet helper first, then creates and adds each FunctionFS function for that configuration. Closing a FunctionFS instance unregisters the composite gadget.

## Dependencies
The file depends on FunctionFS (`u_fs.h`), libcomposite, optional Ethernet/RNDIS helpers, network-device helpers, USB string and OTG helpers, module reference management, and FunctionFS locking assumptions documented in comments.

## Integration Points
`USB_FUNCTIONFS`, `USB_FUNCTIONFS_ETH`, `USB_FUNCTIONFS_RNDIS`, and `USB_FUNCTIONFS_GENERIC` determine the configuration array. Userspace supplies descriptors and endpoints through FunctionFS before the gadget registers. Optional Ethernet modes reuse the same function registry and network helpers as `ether.c`.

## Risks
Registration is gated by `missing_funcs`; one missing or closed FunctionFS mount prevents or tears down the gadget. `gfs_bind()` assumes the FunctionFS lock is held, so callback context matters. The two-dimensional `f_ffs` array is manually allocated and freed. Configurations can leave stale interface pointers, which the code explicitly clears at `next_interface_id`. Error cleanup around optional RNDIS/ECM setup must match the compiled configuration set.

## Test and Build Signals
Build signals include generic-only, ECM, RNDIS, and combined variants. Runtime signals include composite registration only after all FunctionFS functions are mounted and ready, correct teardown on close, successful addition of all FunctionFS functions to each configuration, optional Ethernet enumeration, and no stale interface entries after reconfiguration.
