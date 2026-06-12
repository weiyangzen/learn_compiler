# Research: sources/linux/drivers/scsi/esas2r/atioctl.h

## Purpose

`atioctl.h` defines the user/kernel ioctl ABI for the ATTO ExpressSAS RAID driver. It declares the common Express ioctl envelope, legacy ATTO firmware/parameter/channel requests, CSMI command structures, HBA tunnel command structures, VDA command structures, SMP command structures, status codes, function codes, and ioctl numeric command range.

The file is a contract header rather than executable logic. Its layouts are used by ioctl handling code to interpret user-provided buffers and return structured adapter, RAID, SAS/SATA, firmware, diagnostic, and management data.

## Important APIs/data structures

- `EXPRESS_IOCTL_SIGNATURE`, `EXPRESS_IOCTL_SIGNATURE_SIZE`, and `struct atto_express_ioctl_header` define the common request signature, return code, channel, retry count, and padding.
- Express return codes include success, invalid command, initialization failure, not implemented, bad channel, target errors, bad flash image type, out of resources, general error, and invalid parameter.
- Legacy request structures include firmware upload/download (`atto_firmware_rw_request`), parameter read/write (`atto_param_rw_request`), channel list, and channel info.
- CSMI definitions cover control codes, status codes, and structures for driver info, controller config/status, firmware download, RAID info/config, PHY info/control, link errors, SMP/SSP/STP passthrough, SATA signature, SCSI/device addressing, task management, and connector info. `union atto_ioctl_csmi` and `struct atto_csmi` wrap those command-specific payloads.
- `struct atto_module_info` exposes adapter, PCI device, SCSI host, host number, and node/port or SAS address information.
- HBA tunnel definitions include function/version constants and payloads for adapter info, adapter address, memory read/write, trace, SCSI pass-through, device address, adapter control, and device info. `struct atto_ioctl` wraps HBA function, status, flags, data length, and command-specific union.
- VDA ioctl definitions include SCSI, flash, diagnostics, CLI, SMP, configuration, management, and get-supported-versions command structures. `struct atto_ioctl_vda` wraps VDA function/status, data length, command union, and response data union.
- `struct atto_ioctl_smp` defines direct/discovery SMP request fields, SAS addresses, request/response lengths, status, and flexible data payload.
- `struct atto_express_ioctl` is the top-level ioctl payload containing the common header and a union of all supported request families.
- `EXPRESS_IOCTL_MIN` through `EXPRESS_IOCTL_MAX` define the ioctl command numeric range `0x4500` through `0x450F`, with names mapping each number to the associated payload family.

## Control flow

The implied dispatch flow begins with an ioctl command number in the Express range. The handler validates the `atto_express_ioctl_header` signature and channel, then selects the correct member of `struct atto_express_ioctl.data` based on the ioctl number.

For `EXPRESS_CSMI`, dispatch continues through `struct atto_csmi.control_code`, selecting the matching `union atto_ioctl_csmi` member and filling `status`. For `EXPRESS_IOCTL_HBA`, dispatch uses `struct atto_ioctl.function` and `version`, then selects the matching `data` union member. For `EXPRESS_IOCTL_VDA`, dispatch uses the VDA function/version model and nested `cmd` union. For `EXPRESS_IOCTL_SMP`, dispatch uses `struct atto_ioctl_smp.function`.

Most structures carry bidirectional fields: callers provide selectors, lengths, targets, offsets, or command data, and the driver returns status, residual lengths, sense data, topology/address details, firmware data, VDA data, or passthrough responses.

## Dependencies

This header includes `atvda.h`, which supplies VDA data structures referenced by VDA configuration and management unions, such as VDA config init, device info, group info, partition info, metrics, schedule, cache, buzzer, adapter, temperature, fan, and version data.

It depends on kernel fixed-width types (`u8`, `u16`, `u32`, `u64`) and `__packed` layout annotations. It also references ATTO SAS constants such as invalid PHY and slot identifiers through included headers.

The header is expected to be consumed by ESAS2R ioctl implementation code and any matching user-space tooling that mirrors these ABI layouts.

## Integration points

The primary integration point is the ESAS2R ioctl path, likely the object built from `esas2r_ioctl.o` in the same directory. That code must copy these structures to/from user space, validate lengths and versions, execute the requested adapter operation, and set the matching status codes.

CSMI structures integrate with Common Storage Management Interface consumers. HBA structures integrate with ATTO management tools for adapter info, trace, memory, pass-through, device address, and adapter control operations. VDA structures integrate with ATTO RAID/virtual device management logic and the `atvda.h` model.

The top-level Express command numbers integrate with kernel ioctl registration and user-space command selection. The common signature and channel fields are shared across all request families.

## Risks

This is an ABI header: structure size, packing, field order, flexible arrays, command values, and status values must remain stable for compatible user-space tools. Even small padding or type changes can break ioctl callers.

Several structures contain large inline buffers or flexible data members, such as firmware images, trace contents, VDA version info, SMP data, and top-level union payloads. Ioctl handling must validate user buffer sizes and data lengths before copying or accessing nested payloads.

Many unions depend on command/function selectors. If the ioctl handler trusts the wrong selector or data length, it can interpret user memory as the wrong structure.

Pointer fields in `struct atto_module_info` expose kernel-address-shaped values in a structure that may cross an ioctl boundary. Any use must consider information disclosure and 32-bit versus 64-bit compatibility.

The file mixes packed and unpacked structures. Compatibility code must account for native alignment differences if these structures are exposed to 32-bit user space on a 64-bit kernel.

## Test/build signals

Build signals include successful compilation of ESAS2R ioctl and VDA code against every referenced structure and constant, especially those imported from `atvda.h`.

ABI-oriented tests should verify ioctl command-number dispatch, signature validation, version rejection, status mapping, CSMI/HBA/VDA/SMP union selection, copy size checks, and compatibility behavior for large or flexible payloads.

Runtime management-tool signals include successful adapter info queries, channel enumeration, firmware read/write handling, CSMI pass-through operations, HBA SCSI pass-through, VDA management responses, and robust `IOCTL_INVALID_PARAM` or `ATTO_STS_INV_PARAM` returns for malformed input.
