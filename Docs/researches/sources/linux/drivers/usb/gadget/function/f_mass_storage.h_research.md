# Research: sources/linux/drivers/usb/gadget/function/f_mass_storage.h

## Purpose

`f_mass_storage.h` defines the public configuration and helper API for the USB Mass Storage Function implementation. It exposes module-parameter plumbing, configfs option containers, LUN configuration structures, common setup helpers, and conversion from legacy module parameters into the runtime `fsg_config` consumed by `f_mass_storage.c`.

## Important APIs/Data Structures

- `struct fsg_module_parameters` stores legacy module parameter arrays for LUN backing files and per-LUN flags: `file`, `ro`, `removable`, `cdrom`, `nofua`, counters for each array, total LUN count, and `stall`.
- `FSG_MODULE_PARAMETERS(prefix, params)` expands to module parameters for the fields above. With `CONFIG_USB_GADGET_DEBUG_FILES`, it also exposes `num_buffers`.
- `struct fsg_lun_opts` is the configfs wrapper for an individual LUN group, holding `struct config_group`, the associated `struct fsg_lun *`, and its numeric LUN id.
- `struct fsg_opts` is the configfs function-instance wrapper. It owns `struct fsg_common *common`, the `usb_function_instance`, default `lun0`, default groups, a legacy `no_configfs` flag, a mutex, and a reference count.
- `struct fsg_lun_config` is the declarative per-LUN input: backing filename, read-only/removable/CD-ROM/no-FUA flags, and an inquiry string buffer.
- `struct fsg_config` is the full mass-storage configuration: LUN count and LUN configs, optional operations/private data, vendor/product strings, stall policy, and buffer count.
- Inline helper `fsg_opts_from_func_inst` converts a `usb_function_instance` back to `struct fsg_opts`.
- Prototypes expose lifecycle helpers for sysfs state, buffer allocation, composite-device binding, LUN creation/removal, inquiry-string setup, and module-parameter conversion.

## Control Flow

The header itself contains no runtime control loop, but it defines the handoff between callers and `f_mass_storage.c`. A legacy or configfs caller prepares either `fsg_module_parameters` or `fsg_config`. `fsg_config_from_params` converts legacy values into `fsg_config`, while configfs code populates `fsg_opts` and creates `fsg_lun_config` objects directly.

Common setup proceeds through the declared helpers: allocate/configure a `struct fsg_common`, set the number of pipeline buffers, associate the composite device, create one or more LUNs, set the inquiry string, then allocate and bind a `usb_function`. Cleanup reverses that by removing LUNs, freeing buffers, and releasing common state.

Configfs locking and lifetime are modeled by `fsg_opts.lock` and `fsg_opts.refcnt`. The implementation uses those fields to reject topology or option changes while a function is active.

## Dependencies

The header includes `linux/usb/composite.h` for USB composite types and `storage_common.h` for `FSG_MAX_LUNS`, `INQUIRY_STRING_LEN`, `struct fsg_lun`, and storage helpers. It also relies on configfs types through included kernel headers reachable from composite/configfs users.

## Integration Points

- Included by `f_mass_storage.c` to implement the declared structures and helpers.
- Used by legacy mass-storage gadget code that needs `FSG_MODULE_PARAMETERS`, `struct fsg_config`, and the exported common helpers.
- Configfs integration depends on `struct fsg_opts` and `struct fsg_lun_opts` matching the implementation's container conversions.
- `storage_common.h` supplies the underlying LUN representation and storage attribute helpers used by the implementation.

## Risks

- The parameter macros generate module parameter names by token concatenation; changing field names or prefixes changes the external module API.
- `fsg_lun_config` uses narrow `char` flags rather than `bool`; callers must preserve the expected truth-value semantics.
- `fsg_opts` embeds lifetime and locking policy used by configfs. Any layout or reference-count change must stay synchronized with `f_mass_storage.c`.
- `fsg_common` is forward-declared, so users cannot inspect it directly. All mutation must go through the declared helpers to preserve invariants.
- `FSG_MAX_LUNS` and inquiry string lengths come from `storage_common.h`; mismatched assumptions in callers would surface as truncated strings or rejected LUN ids.

## Test/Build Signals

- Build signals: all users of the mass-storage function should compile with this header and resolve the exported helper symbols from `f_mass_storage.c`.
- Module parameter signal: generated parameters should include file, ro, removable, cdrom, nofua, luns, stall, and optionally num_buffers when debug files are enabled.
- Configfs signal: creating a mass-storage function instance should allocate `fsg_opts`, default `lun0`, and expose the attributes implied by these structures.
- Legacy configuration signal: `fsg_config_from_params` should map absent file parameters to removable/no-medium behavior and clamp LUN count to `FSG_MAX_LUNS`.
