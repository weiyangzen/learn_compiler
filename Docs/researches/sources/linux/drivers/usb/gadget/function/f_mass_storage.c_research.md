# Research: sources/linux/drivers/usb/gadget/function/f_mass_storage.c

## Purpose

`f_mass_storage.c` implements the USB composite Mass Storage Function. It presents one or more file-backed LUNs to a USB host as Bulk-Only Transport storage, translating USB class requests and CBWs into a small SCSI command set over backing files. The file also provides the configfs function instance, LUN creation/removal, optional sysfs LUN attributes, endpoint binding, and module-parameter conversion support used by legacy gadget paths.

## Important APIs/Data Structures

- `struct fsg_common` is the shared state for a mass-storage function instance: gadget/composite pointers, endpoint-0 request state, active `struct fsg_dev`, buffer pipeline, LUN table, SCSI command state, exception state, wait queues, backing-file semaphore, and the main kernel thread.
- `struct fsg_dev` wraps `struct usb_function` and owns the active bulk IN/OUT endpoints, interface number, and endpoint state bits.
- The buffer pipeline uses `struct fsg_buffhd` from `storage_common.h`; each buffer head carries shared data storage plus bulk IN/OUT requests and state transitions such as empty, receiving, full, and sending.
- USB function callbacks are `fsg_bind`, `fsg_unbind`, `fsg_setup`, `fsg_set_alt`, `fsg_disable`, and `fsg_free`.
- Exported common helpers include `fsg_common_set_sysfs`, `fsg_common_set_num_buffers`, `fsg_common_free_buffers`, `fsg_common_set_cdev`, `fsg_common_create_lun`, `fsg_common_create_luns`, `fsg_common_remove_lun`, `fsg_common_remove_luns`, `fsg_common_set_inquiry_string`, and `fsg_config_from_params`.
- Configfs objects include `struct fsg_opts` and `struct fsg_lun_opts`, with attributes for global `stall` and optional debug `num_buffers`, plus LUN `file`, `ro`, `removable`, `cdrom`, `nofua`, `inquiry_string`, and `forced_eject`.

## Control Flow

Binding validates that at least one LUN exists, attaches strings and composite device state when used through configfs, starts `fsg_main_thread` if needed, assigns one interface, autoconfigures bulk IN and OUT endpoints, mirrors endpoint addresses to HS/SS descriptors, and assigns descriptors.

Endpoint activation is delayed through the exception path. `fsg_set_alt` raises `FSG_STATE_CONFIG_CHANGE` with the target `fsg_dev`; the main thread handles that exception, calls `do_set_interface`, enables/configures endpoints, allocates per-buffer requests, and marks all existing LUNs with reset unit attention. `fsg_disable` disables endpoints and raises a config-change exception with no active function.

Control endpoint handling in `fsg_setup` supports Mass Storage class reset and get-max-LUN. Reset is converted into `FSG_STATE_PROTOCOL_RESET` and returns delayed status; get-max-LUN responds directly from the populated LUN table.

The data path is driven by `fsg_main_thread`. In normal state it waits for a CBW using `get_next_command`, validates it in `received_cbw`, dispatches a SCSI opcode through `do_scsi_command`, formats or transfers data through helpers such as `do_read`, `do_write`, `do_inquiry`, `do_request_sense`, `do_mode_sense`, and `do_read_capacity`, then sends the final CSW in `send_status`. Exceptions interrupt file I/O by signal and are normalized in `handle_exception`.

LUN lifecycle flows through `fsg_common_create_lun`, which allocates a `struct fsg_lun`, applies read-only/removable/CD-ROM flags, optionally registers a LUN device for sysfs attributes, opens the configured backing file, and stores it in `common->luns[id]`. Removal unregisters sysfs, closes the backing file, and frees the LUN.

## Dependencies

The file depends on Linux block/file APIs, kernel threads, completions, wait queues, semaphores, signals, spinlocks, unaligned access helpers, configfs support, USB chapter 9/composite/gadget APIs, and `storage_common.h` for SCSI constants, descriptors, LUN helpers, and buffer definitions. It also includes `f_mass_storage.h` for externally visible configuration structures and exported helper prototypes.

## Integration Points

- USB composite registration is via `DECLARE_USB_FUNCTION_INIT(mass_storage, fsg_alloc_inst, fsg_alloc)`.
- Composite core calls the `usb_function` callbacks for binding, setup requests, alternate setting changes, disable, unbind, and free.
- Configfs creates and mutates function instances through `fsg_alloc_inst`, `fsg_lun_make`, `fsg_lun_drop`, and the attribute methods.
- Legacy gadget users can build an `fsg_config` from module parameters with `fsg_config_from_params`, then create LUNs and configure the shared `fsg_common`.
- Backing storage integration is delegated to `storage_common.h` helpers such as `fsg_lun_open`, `fsg_lun_close`, and `fsg_store_file`.
- Host-visible protocol integration is USB Mass Storage Bulk-Only Transport with SCSI command emulation over bulk endpoints.

## Risks

- The file has complex asynchronous state: IRQ completion handlers, control requests, and the main thread coordinate through wait queues, signals, atomics, and spinlocks. Reordering state updates can create hung I/O or lost delayed status.
- `fsg_common_release` must stop the thread before freeing LUNs and buffers; lifetime mistakes can leave endpoint completions or backing-file access racing freed memory.
- The CBW validation and SCSI phase-error handling encode Bulk-Only Transport corner cases. Changes can regress host compatibility, especially with buggy hosts the code explicitly tolerates.
- Backing-file changes are protected by `filesem`; bypassing it risks file replacement during active read/write.
- Configfs mutation is blocked while referenced through `opts->refcnt`; relaxing that guard can allow descriptor or LUN topology changes after bind.
- Endpoint stall behavior is conditional on UDC support. Incorrect use of stalls can break controllers that cannot recover cleanly.

## Test/Build Signals

- Build signals: successful compilation of the USB gadget function with `f_mass_storage.c`, `storage_common.h`, and `f_mass_storage.h`; no missing exported symbols for the common helper API; no descriptor assignment failures in `fsg_bind`.
- Runtime bind signals: at least one LUN must exist or bind returns `-EINVAL`; endpoint autoconfiguration must provide bulk IN and OUT endpoints or bind fails.
- Enumeration signals: host should see the Mass Storage interface string and be able to issue class reset and get-max-LUN requests.
- Functional signals: SCSI `INQUIRY`, `TEST_UNIT_READY`, `READ_CAPACITY`, reads, writes, request sense, and medium removal paths should work against configured LUN files.
- Error-path signals: invalid CBWs should wedge/stall as coded, reset should recover endpoint state, backing-file removal/eject should update sense data, and unbind should terminate the I/O thread.
