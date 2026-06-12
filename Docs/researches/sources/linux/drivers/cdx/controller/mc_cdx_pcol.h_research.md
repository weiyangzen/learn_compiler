# Research: sources/linux/drivers/cdx/controller/mc_cdx_pcol.h

## Purpose
This header is the protocol catalog for CDX MCDI communication. It defines wire-format header fields, error codes, payload size limits, and the command-specific layout macros used by the controller-side MCDI helpers.

## Important APIs/data structures
- MCDI framing macros such as `MCDI_HEADER_*`, `MCDI_CTL_SDU_LEN_MAX_V2`, and `MCDI_PCOL_VERSION`.
- Error code definitions `MC_CMD_ERR_*` that are translated into Linux errno values by `mcdi.c`.
- CDX command definitions and field offsets including:
  - `MC_CMD_CDX_BUS_ENUM_BUSES`
  - `MC_CMD_CDX_BUS_ENUM_DEVICES`
  - `MC_CMD_CDX_BUS_GET_DEVICE_CONFIG`
  - `MC_CMD_CDX_BUS_DOWN` / `MC_CMD_CDX_BUS_UP`
  - `MC_CMD_CDX_DEVICE_RESET`
  - `MC_CMD_CDX_DEVICE_CONTROL_SET`
  - `MC_CMD_CDX_DEVICE_WRITE_MSI_MSG`
  - `MC_CMD_CDX_DEVICE_CONTROL_GET`

## Control flow
- This file contains no executable logic. Instead, `mcdi.c`, `mcdi_functions.c`, and `mcdid.h` use its constants to build request headers, parse response buffers, and identify command payload lengths and field offsets.
- The macros define the exact sizes that helper code validates against `outlen`.

## Dependencies
- Consumed through `mcdid.h`.
- Depends conceptually on the firmware implementing protocol version 2 semantics described here.

## Integration points
- Acts as the common schema shared by Linux controller code and CDX firmware.
- The field definitions directly drive resource decoding, MSI programming, bus/device enumeration, and control-flag updates in `mcdi_functions.c`.

## Risks
- Any drift between firmware and this header breaks parsing or command construction silently until length checks or error codes fail.
- Because the header is macro-heavy and generated-looking, it is difficult to audit manually; incorrect offset use in callers is easy to miss.
- The protocol size limits (`MCDI_CTL_SDU_LEN_MAX`) are security- and robustness-relevant because transport code trusts them for buffer sizing.

## Test/build signals
- Compile success of MCDI helper code is the first signal.
- Runtime signals are strict output-length checks in `mcdi_functions.c` and successful response parsing in `mcdi.c`.
- Firmware interoperability is the real validation surface for this header.
