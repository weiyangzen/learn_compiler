# Research: sources/linux/drivers/usb/gadget/legacy/tcm_usb_gadget.c

## Purpose

`tcm_usb_gadget.c` is the legacy USB target gadget wrapper. It connects the USB gadget composite framework to the target-core USB mass-storage/UAS function named `tcm`.

## Important APIs and Data Structures

The file defines `usbg_device_desc`, string tables, one `usb_configuration`, global `fi_tcm` and `f_tcm`, and `usbg_driver`. It manipulates `struct f_tcm_opts` dependency fields so the target function can attach or detach the composite gadget when target configuration becomes available.

## Control Flow

Module init obtains a `tcm` function instance, fills dependency callbacks (`usbg_attach()` and `usbg_detach()`), marks the module as dependent, enables attach, and names the instance `tcm-legacy`. When the target layer invokes attach, `usb_composite_probe()` registers `usbg_driver`. `usb_target_bind()` assigns string IDs and adds the single configuration. `tcm_do_config()` gets the TCM function and adds it. Detach unregisters the composite driver; unbind releases the function object.

## Dependencies

Dependencies include USB composite/gadget headers, USB storage constants, SCSI target-core headers, configfs headers, and `u_tcm.h`.

## Integration Points

The key integration is reversed compared with normal legacy gadgets: the TCM function instance controls when the composite driver attaches through callbacks. The actual storage protocol and target fabric behavior live in the TCM function and target core.

## Risks

Lifecycle coupling between the target fabric and composite registration is subtle. `fi_tcm` remains module-global, while `f_tcm` exists only after configuration binding. Missing target setup can leave the module loaded but no USB gadget registered.

## Test and Build Signals

Build with USB TCM function and target core support. Runtime signals include successful `tcm-legacy` instance setup, target configuration causing gadget attach, host enumeration as a storage/UAS target, correct detach unregistering the composite driver, and function reference cleanup on module exit.
