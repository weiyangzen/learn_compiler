# Research: sources/linux/include/uapi/linux/vfio_ccw.h

## Purpose

`vfio_ccw.h` defines UAPI region payloads for the VFIO channel-command-word device driver on s390. It exposes fixed binary layouts for subchannel I/O, asynchronous channel commands, subchannel information reads, and channel report words.

## Important APIs/Data Structures

- `struct ccw_io_region` is the always-present START SUBCHANNEL region. It carries an ORB area, SCSW area, IRB area, and `ret_code`, with fixed sizes `ORB_AREA_SIZE`, `SCSW_AREA_SIZE`, and `IRB_AREA_SIZE`.
- `VFIO_CCW_ASYNC_CMD_HSCH` and `VFIO_CCW_ASYNC_CMD_CSCH` identify asynchronous halt and clear subchannel commands.
- `struct ccw_cmd_region` carries a command selector and result code for capability-controlled asynchronous commands.
- `struct ccw_schib_region` exposes a fixed-size `schib_area`; reading it triggers a hardware `stsch()`.
- `struct ccw_crw_region` returns a channel report word plus padding.

## Control Flow

This header has no functions. The behavioral flow is region-based: userspace discovers VFIO CCW regions through the generic VFIO region-info API, maps or reads/writes these packed structures, and specific region access triggers the underlying CCW operation. The I/O region is always present, while async command, SCHIB, and CRW regions are controlled by capabilities.

## Dependencies

The file depends only on `<linux/types.h>` for UAPI integer types. It also relies on VFIO region subtype IDs from `vfio.h`, though it does not include that header directly.

## Integration Points

- The structures back VFIO regions identified by `VFIO_REGION_TYPE_CCW` and subtypes such as `VFIO_REGION_SUBTYPE_CCW_ASYNC_CMD`, `VFIO_REGION_SUBTYPE_CCW_SCHIB`, and `VFIO_REGION_SUBTYPE_CCW_CRW`.
- VFIO CCW userspace, typically a VMM, uses these payloads after opening a CCW VFIO device through the generic VFIO API.
- The packed layouts interface directly with s390 channel subsystem concepts: ORB, SCSW, IRB, SCHIB, and CRW.

## Risks

All structures are `__packed`, so consumers must not assume natural alignment. The fixed byte arrays encode architecture-defined data blocks; incorrect sizing or endian handling will break device emulation. Some operations are side-effecting, especially reading the SCHIB region, so tools that inspect regions must avoid accidental command triggers.

## Test/Build Signals

Build signals include successful UAPI compilation and ABI layout checks for packed sizes. Runtime validation should cover VFIO region discovery, START SUBCHANNEL request/result behavior, async command capability detection, SCHIB read side effects, and CRW delivery through the advertised region.
