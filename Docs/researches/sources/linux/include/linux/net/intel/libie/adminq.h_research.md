# Research: sources/linux/include/linux/net/intel/libie/adminq.h

## Purpose
This header defines common Intel Ethernet Admin Queue descriptor formats, command parameter layouts, firmware logging command structures, resource/capability constants, AQ flags, and firmware return codes. It is a wire-format contract between drivers and device firmware.

## Important APIs/Data Structures
- `LIBIE_CHECK_STRUCT_LEN()` statically asserts firmware-visible structure sizes.
- `struct libie_aqc_generic`, `libie_aqc_get_ver`, `libie_aqc_driver_ver`, `libie_aqc_req_res`, `libie_aqc_list_caps`, and `libie_aqc_list_caps_elem` model specific AQ command payloads.
- Capability constants such as `LIBIE_AQC_CAPS_RSS`, `LIBIE_AQC_CAPS_MSIX`, `LIBIE_AQC_CAPS_RDMA`, and many others identify reported device/function capabilities.
- `enum libie_adminq_opc` defines firmware logging opcodes.
- `enum libie_aqc_fw_logging_mod`, `struct libie_aqc_fw_log`, and `struct libie_aqc_fw_log_cfg_resp` define firmware log module and command payloads.
- `struct libie_aq_desc` is the 32-byte AQ descriptor with flags, opcode, data length, return value, cookies, and a 16-byte command union.
- `enum libie_aq_err` lists firmware return codes, and `libie_aq_str()` converts them to text.

## Control Flow
Drivers fill a `struct libie_aq_desc`, choose an opcode and command-specific union member, optionally attach an indirect buffer described by address fields and flags, then post the descriptor to firmware. Firmware completes descriptors by setting completion/error flags, return values, and command response fields. `libie_aq_raw()` provides raw access to the 16-byte parameter area.

## Dependencies
The header depends on `linux/build_bug.h` and `linux/types.h`. It uses little-endian integer types and kernel bit macros for firmware-defined bitfields.

## Integration Points
It integrates common Intel Ethernet drivers with firmware Admin Queue commands, capability discovery, resource locking, driver version reporting, and firmware logging. `fwlog.h` depends on this header for module IDs and AQ command structures.

## Risks
Structure size and endianness are firmware ABI-critical; any layout drift breaks hardware communication. Indirect buffer lengths are capped by `LIBIE_AQ_MAX_BUF_LEN`, and large-buffer flags must match buffer size. Resource timeout constants imply long waits for NVM writes and must be handled without blocking inappropriate contexts.

## Test/Build Signals
Static assertions are the strongest build signal for descriptor layout. Runtime signals include successful get-version, driver-version, resource request/release, capability listing, firmware logging commands, correct AQ error decoding, and firmware completion flag handling.
