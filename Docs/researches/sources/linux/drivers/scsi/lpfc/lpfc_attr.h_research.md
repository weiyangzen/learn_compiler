# Research: sources/linux/drivers/scsi/lpfc/lpfc_attr.h

## Purpose

`lpfc_attr.h` is a macro catalog for declaring LPFC module parameters and matching sysfs device attributes. It keeps repetitive attribute declarations compact by combining five operations into one macro invocation: define the module parameter storage, register it as a kernel module parameter, attach the module-parameter description, invoke generated init/show/set/store helper macros, and optionally create a `DEVICE_ATTR`.

The header does not define standalone functions or structures. Its purpose is code generation through C preprocessor macros that are consumed by `lpfc_attr.c`.

## Important APIs and Data Structures

The macros generate or reference these kinds of objects:

- `static uint lpfc_<name>` or `static uint64_t lpfc_<name>`: module-parameter backing storage.
- `module_param()` or `module_param(..., ullong, ...)`: kernel module parameter registration.
- `MODULE_PARM_DESC()`: human-readable module parameter description.
- `lpfc_param_*` or `lpfc_vport_param_*` helpers: generated init/show/set/store functions for HBA or vport `cfg_*` fields.
- `static DEVICE_ATTR(...)`: sysfs device attribute object, usually named `dev_attr_lpfc_<name>`.

The HBA-level families are:

- `LPFC_ATTR`: module parameter plus HBA init only, without sysfs show/store.
- `LPFC_ATTR_R`: read-only HBA sysfs attribute with decimal formatting.
- `LPFC_ATTR_RW`: read/write HBA sysfs attribute with decimal formatting.
- `LPFC_BBCR_ATTR_RW`: BBCR-specific read/write declaration using literal mode values rather than `S_IRUGO | S_IWUSR`.
- `LPFC_ATTR_HEX_R`: read-only HBA sysfs attribute with hexadecimal formatting.
- `LPFC_ATTR_HEX_RW`: read/write HBA sysfs attribute with hexadecimal formatting.

The vport-level families mirror those patterns:

- `LPFC_VPORT_ATTR`: module parameter plus vport init only.
- `LPFC_VPORT_ATTR_R`: read-only decimal vport sysfs attribute.
- `LPFC_VPORT_ULL_ATTR_R`: read-only unsigned-long-long module parameter stored as `uint64_t`.
- `LPFC_VPORT_ATTR_RW`: read/write decimal vport sysfs attribute.
- `LPFC_VPORT_ATTR_HEX_R`: read-only hexadecimal vport sysfs attribute.
- `LPFC_VPORT_ATTR_HEX_RW`: read/write hexadecimal vport sysfs attribute.

## Control Flow

The header itself has no runtime control flow. Its control effect happens at compile time when a macro invocation expands in `lpfc_attr.c`.

For a read-only HBA attribute such as `LPFC_ATTR_R(name, defval, minval, maxval, desc)`, expansion creates backing storage, registers `lpfc_name` as a read-only module parameter, emits a module description, generates a `lpfc_name_show()` function, generates a `lpfc_name_init()` function, and creates a read-only `DEVICE_ATTR(lpfc_name, ...)`.

For a read/write HBA attribute, expansion adds `lpfc_name_set()` and `lpfc_name_store()` and creates a writable sysfs attribute. The vport macros follow the same sequence but call the `lpfc_vport_param_*` generated helper family so the resulting functions act on `struct lpfc_vport` configuration fields rather than `struct lpfc_hba` fields.

Hex variants change only the generated show helper, selecting `%#x` formatting through the corresponding hex show macro. The unsigned-long-long vport variant changes only the backing storage type and `module_param()` type to support larger values.

## Dependencies

This header depends on the including C file to have already defined the helper macros it names: `lpfc_param_show`, `lpfc_param_hex_show`, `lpfc_param_init`, `lpfc_param_set`, `lpfc_param_store`, `lpfc_vport_param_show`, `lpfc_vport_param_hex_show`, `lpfc_vport_param_init`, `lpfc_vport_param_set`, and `lpfc_vport_param_store`.

It also depends on Linux module and device attribute APIs being visible: `module_param`, `MODULE_PARM_DESC`, `DEVICE_ATTR`, permission constants such as `S_IRUGO` and `S_IWUSR`, and the `ullong` module-parameter type. Because it emits `static` symbols, the header is intended for controlled inclusion in the attribute implementation, not broad inclusion from many translation units.

## Integration Points

The integration point is the long list of LPFC tunables in `lpfc_attr.c`. Each macro invocation in that file creates a module parameter and, for the `_R`, `_RW`, and hex variants, a sysfs attribute that can then be added to `lpfc_hba_attrs[]` or `lpfc_vport_attrs[]`.

The generated init functions are later called by `lpfc_get_cfgparam()` or `lpfc_get_vport_cfgparam()` to transfer module parameter values into runtime configuration fields. Generated show/store functions are used by sysfs through the emitted `DEVICE_ATTR` objects.

## Risks

The macros assume a strict naming convention. `LPFC_ATTR_RW(foo, ...)` expects the generated helper macros to access `phba->cfg_foo`; `LPFC_VPORT_ATTR_RW(foo, ...)` expects `vport->cfg_foo`. If the runtime structure member name diverges from the macro argument, the build fails or the wrong behavior is introduced by selecting the wrong macro family.

Because the macros combine module registration, helper generation, and sysfs declaration, a single invocation changes several externally visible surfaces at once. An attribute added with `_RW` is both a module parameter and a writable sysfs file; choosing `_R` vs `_RW`, HBA vs vport, or decimal vs hex changes user-visible ABI.

The header uses literal mode `0444 | 0644` in `LPFC_BBCR_ATTR_RW`, which evaluates to a permissive mode mask by bitwise OR. Changes around this macro should be reviewed carefully because sysfs permission mistakes would expose or hide runtime control unexpectedly.

The absence of include guards is intentional only if the file is included in a narrow implementation context. Including it from multiple C files that also instantiate the macros would create duplicate static module parameters or duplicate device attributes.

## Test and Build Signals

Compile-time coverage is the primary signal. Any macro invocation with a missing `cfg_*` field, missing helper macro, malformed permission symbol, or duplicate generated symbol should fail during driver compilation.

Runtime signals come from sysfs and module parameter enumeration. For each macro-instantiated attribute, verify that the module parameter exists with the expected read-only permission, that expected sysfs files appear in the HBA or vport attribute group, and that read/write behavior matches the selected macro family.

Regression tests should focus on adding or changing attributes: confirm the default/min/max values are enforced by the generated init and set paths, decimal and hex show functions format as expected, writable attributes reject malformed input, and vport macros affect only vport configuration while HBA macros affect only HBA configuration.
