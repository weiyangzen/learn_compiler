# Research: sources/linux/drivers/usb/gadget/function/f_tcm.c

## Purpose

`f_tcm.c` implements the USB gadget target function for SCSI storage over USB. It supports both Bulk-Only Transport (BOT/BBB) and USB Attached SCSI (UAS/UASP), and bridges USB command/data/status phases into the Linux target core fabric so configfs-created target portal groups, sessions, and LUNs can be exported through a USB gadget.

## Important APIs/Data Structures

The USB function state is `struct f_uas` from `u_tcm.h`, reached by `to_f_uas()`. It owns the USB endpoints, command slots, UAS streams, flags indicating BOT/UAS/enabled/stream modes, stream hash, and the attached `usbg_tpg`. `struct usbg_cmd` represents one SCSI command or task-management request and embeds `struct se_cmd` for target-core submission.

`tpg_instances` is a single-entry registry connecting one USB function instance to one `usbg_tpg`. Target fabric state is represented by `struct usbg_tport`, `struct usbg_tpg`, and `struct tcm_usbg_nexus`. The fabric operations table `usbg_ops` maps target-core callbacks to USB responses: write pending, data-in queueing, status queueing, task-management response, aborted task, TPG/WWN creation, LUN link/unlink, and nexus management.

USB descriptors expose one interface with alternate setting `USB_G_ALT_INT_BBB` for BOT and `USB_G_ALT_INT_UAS` for UAS. UAS uses separate bulk endpoints and pipe-usage descriptors for data-in, data-out, status, and command, with SS companion descriptors enabling streams.

## Control Flow

Module init registers both the USB function and the target fabric template. `tcm_alloc_inst()` reserves the single function-instance slot, initializes dependency state, and sets callbacks used when the configfs instance is named or registered. `usbg_make_tpg()` binds a target TPG to the waiting function instance, establishes configfs/module dependencies, allocates a workqueue, and registers the TPG with target core. `tcm_usbg_make_nexus()` creates the target session backing command tags.

`tcm_bind()` verifies the function can attach, attaches strings, allocates one interface ID shared by BOT and UAS altsettings, autoconfigures the four endpoint roles, patches endpoint addresses across speed descriptors, and assigns descriptor tables.

`tcm_set_alt()` schedules `tcm_delayed_set_alt()` and returns delayed status. The worker cleans up the old transport and calls either `bot_set_alt()` or `uasp_set_alt()`. BOT enables IN/OUT endpoints, allocates command/data/status requests, and queues a CBW receive. UAS enables data-in, data-out, command, and status endpoints, uses streams at super speed, allocates per-command stream resources, and queues command receive requests.

BOT command flow starts in `bot_cmd_complete()`, validates and submits a CBW through `bot_submit_command()`, then queues work to target core. UAS command flow starts in `uasp_cmd_complete()` and `usbg_submit_command()`, validates command/task-management IUs, detects overlapped tags with `stream_hash`, allocates a target tag, and queues work. Target-core callbacks return through `usbg_send_write_request()`, `usbg_send_read_response()`, and `usbg_send_status_response()`, which dispatch to BOT or UAS-specific USB request sequences.

## Dependencies

This file depends on USB composite/gadget APIs, USB storage and UAS constants, SCSI opcode definitions, Linux target core fabric APIs, configfs, workqueues, completions, sbitmap target tag allocation, scatter-gather support, and local `tcm.h`/`u_tcm.h` definitions. It assumes a configured target-core LUN and nexus before useful SCSI commands can run.

## Integration Points

The function registers as `tcm` and the fabric registers as `"usb_gadget"`. It integrates with USB composite via bind, set-alt/get-alt, setup, disable, unbind, and free callbacks. It integrates with target configfs through WWN/TPG creation, `nexus` attribute management, target session allocation, and LUN link/unlink callbacks. It integrates with BOT class control handling for `GET_MAX_LUN` and reset requests, and with UAS hosts through command/status/data pipe usage descriptors and stream IDs.

## Risks

This is a high-risk concurrency file. Commands move through USB completion context, workqueues, target-core callbacks, endpoint dequeue/abort paths, and delayed set-alt cleanup. Overlapped UAS tag handling intentionally waits briefly to avoid false overlap failures, so timing-sensitive hardware can expose edge cases. BOT and UAS share command helpers but have different status/data phase rules. Scatter-gather unsupported gadgets require temporary buffers and copies. TPG/function coupling is limited to one instance, and dependency state must be unwound correctly on TPG drop, function unregistration, and module exit.

## Test/Build Signals

Build signals include successful compilation with target core, USB gadget composite, USB storage/UAS headers, and local TCM structures. Runtime tests should create the `tcm` function and `usb_gadget` target fabric configfs objects in the correct order, create a `naa.*` nexus, link at least one LUN, bind the gadget, and verify BOT enumeration and `GET_MAX_LUN`. UAS tests should run at super speed when possible to exercise streams, READ/WRITE data paths, status IUs, task-management responses, overlapped tag handling, reset/disable cleanup, and unbind/module-exit teardown without leaked target sessions or queued USB requests.
