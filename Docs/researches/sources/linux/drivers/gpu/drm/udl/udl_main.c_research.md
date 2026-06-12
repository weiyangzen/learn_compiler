# Research: sources/linux/drivers/gpu/drm/udl/udl_main.c

## Purpose
Handles UDL USB device initialization, vendor descriptor parsing, control-channel selection, URB pool allocation, submission, completion, synchronization, and USB teardown.

## Important APIs and Data Structures
Defines transfer constants, `udl_parse_vendor_descriptor()`, `udl_select_std_channel()`, `udl_urb_completion()`, `udl_get_urb()`, `udl_submit_urb()`, `udl_sync_pending_urbs()`, `udl_init()`, and `udl_drop_usb()`. Uses `struct urb_list` and `struct urb_node` from `udl_drv.h`.

## Control Flow
Initialization sets USB autosuspend, reads descriptors to obtain limits, selects the standard request channel, allocates a fixed pool of bulk URBs, and initializes modesetting. URB allocation builds buffers and attaches completion callbacks. Submission fills a bulk URB and increments available/waiting state through completion. Sync waits until all URBs return. Drop frees the URB list.

## Dependencies
Depends on Linux unaligned helpers, USB APIs, DRM print/probe helpers, and UDL modeset declarations.

## Integration Points
Called from `udl_drv.c` probe, disconnect, suspend, and reset-resume paths. `udl_modeset.c` and `udl_transfer.c` consume the URB get/submit/completion APIs for display updates.

## Risks
URB waitqueue and mutex handling must avoid leaks and deadlocks. Failed submissions manually call completion, so completion must tolerate both USB and local paths. Descriptor parsing controls maximum pixel limits.

## Test and Build Signals
Signals include successful URB pool creation, clean completion accounting under stress, no pending URBs after suspend/disconnect, and valid mode config initialization.
