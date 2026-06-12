# Research: sources/linux/drivers/scsi/elx/efct/efct_scsi.h

## Purpose

`efct_scsi.h` declares the EFCT SCSI-facing API used by unsolicited frame handling, LIO target-core glue, xport registration, and hardware dispatch. It defines command/data flags, completion statuses, TMF enums, SGL and response structures, vport metadata, callback types, and exported target/transport functions.

## Important APIs/Data Structures

- Command flags: `EFCT_SCSI_CMD_DIR_IN`, `DIR_OUT`, task attributes, ACA, first-burst error/abort flags.
- Data/status flags: `EFCT_SCSI_LAST_DATAPHASE`, `EFCT_SCSI_NO_AUTO_RESPONSE`, `EFCT_SCSI_LOW_LATENCY`, WQ steering masks, and WQ class helpers.
- `struct efct_scsi_cmd_resp`: SCSI status, qualifier, response data, sense data, residual, and response wire length.
- `struct efct_vport`: FC transport host/vport metadata and NPIV WWNs.
- `enum efct_scsi_io_status`: normalized callback statuses from good through abort, DIF, CRC, no IO, timeout, shutdown, and nexus lost.
- Callback types: `efct_scsi_io_cb_t` and `efct_scsi_rsp_io_cb_t`.
- TMF enums: `efct_scsi_tmf_cmd` and `efct_scsi_tmf_resp`.
- `struct efct_scsi_sgl`: software SGL entry with data and optional DIF address.
- Public APIs: IO allocation/free, target driver/device/nport/initiator lifecycle, command/TMF receive, read/write/status/TMF response send, target abort, FC transport register/release, vport create/delete, IO dispatch, pending drain, and BA_RJT send.

## Control Flow

The header divides the target path into three phases. Unsolicited FCP parsing allocates an IO and calls `efct_scsi_recv_cmd()` or `efct_scsi_recv_tmf()`. LIO target-core callbacks drive data/status through `efct_scsi_send_rd_data()`, `efct_scsi_recv_wr_data()`, `efct_scsi_send_resp()`, and `efct_scsi_send_tmf_resp()`. The dispatch layer binds those requests to HW IOs through `efct_scsi_io_dispatch()` and completes through registered callbacks. Transport lifecycle functions register FC templates and create/remove SCSI hosts or vports.

## Dependencies

The header includes `<scsi/scsi_host.h>` and `<scsi/scsi_transport_fc.h>`. It references EFCT/EFC node and nport types, `struct efct_io`, FC frame headers, target SGL/status structures, and kernel integer types.

## Integration Points

- `efct_scsi.c` implements the IO/data/status/abort APIs.
- `efct_lio.c` implements target driver lifecycle and command/TMF receive APIs declared here.
- `efct_xport.c` implements FC transport registration, SCSI host creation/removal, and vport functions declared here.
- `efct_unsol.c` calls command/TMF receive, IO allocation, and BA_RJT helpers.
- `efct_io.h` uses callback types and status/TMF definitions in `struct efct_io`.

## Risks

- Flag direction naming is easy to confuse: FCP write-data maps to initiator-to-target and LIO DMA_TO_DEVICE, while read-data maps to target-to-initiator.
- WQ steering bits share the `flags` field with data/status flags; masks and shifts must be applied consistently.
- Callback ownership semantics are not obvious from prototypes; implementers must know whether callbacks free IOs or target-core commands.
- Vport and transport functions are declared here but implemented in `efct_xport.c`, so changes span multiple files.

## Test/Build Signals

Build should catch prototype drift across `efct_scsi.c`, `efct_lio.c`, `efct_xport.c`, and `efct_unsol.c`. Runtime signals include correct flag translation from FCP commands, expected SCSI status callback values, vport registration through FC transport, and successful target data/status/TMF operations.
