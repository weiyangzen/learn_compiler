# Research: sources/linux/drivers/scsi/fnic/fdls_fc.h

## Purpose

`fdls_fc.h` declares Fibre Channel and FCoE constants, frame helpers, and packed frame structures used by fnic fabric discovery, target discovery, FDMI registration, RSCN handling, and FIP login payload construction. It centralizes the FC service wire formats used by `fdls_disc.c` and `fip.c`.

## Important APIs/Data Structures

- Constants define FC/FCoE payload limits, default FC-PH values, B2B credit, RDF size, ELS request/reply F_CTL values, FCP service parameter bits, unassigned OXID/RXID, and FCoE header offsets.
- `FNIC_LOGI_*` macros access and set FLOGI/PLOGI common service parameters, WWPN, WWNN, R_A_TOV, E_D_TOV, and feature bits.
- `FNIC_STD_SET_*` and `FNIC_STD_GET_*` macros set and read FC frame header fields, port IDs, OX_ID/RX_ID, names, and CT command values.
- `FNIC_FC_FRAME_*` macros classify FC frames by R_CTL, TYPE, F_CTL, and CS_CTL values.
- Packed frame structures combine `struct fc_frame_header` with standard Linux FC payload structures for FLOGI/PLOGI, LS_ACC, LS_RJT, ADISC, RLS, ABTS BA_ACC/BA_RJT, PRLI, RPN_ID, FDMI RHBA/RPA, RFT_ID, RFF_ID, GPN_FT, RLS, SCR, RSCN, and LOGO.
- `struct fc_gpn_ft_rsp_iu` models one GPN_FT response entry with control byte, FCID, reserved field, and WWPN.

## Control Flow

The header has no runtime flow. It supplies macros and structure definitions used by implementation code to construct, validate, and parse FC frames. Frame construction code fills packed structures, uses `FNIC_STD_SET_*` helpers for multi-byte fields, and sends the resulting FCoE frame. Receive code uses `FNIC_FC_FRAME_*` predicates and `FNIC_STD_GET_*` helpers to validate frame type, source/destination IDs, exchange IDs, and CT commands.

## Dependencies

- Includes Linux SCSI and FC headers: SCSI core, FC ELS, FC frame service, name server, generic services, management server, FC encapsulation, and FCoE.
- Includes `<linux/minmax.h>` and Ethernet UAPI headers.
- Used directly by `fdls_disc.c`, `fip.h`, and `fip.c`.

## Integration Points

`fdls_disc.c` uses these structures for all FDLS FC frame construction and parsing. `fip.h` embeds `struct fc_std_flogi` in FIP FLOGI descriptors. `fnic.h` debug helpers use the getter macros to print frame metadata. The `FNIC_ETH_FCOE_HDRS_OFFSET` macro is the bridge between Ethernet/FCoE buffer allocation and FC payload placement.

## Risks

- The setter/getter macros often evaluate arguments directly and assume valid lvalues; misuse can create subtle bugs.
- F_CTL helpers sometimes work at byte granularity and sometimes through big-endian 24-bit helpers, so callers must provide values in the expected shifted form.
- Packed wire structures must stay aligned with Linux FC structure definitions and FC standards.
- Limits such as frame sizes, minimum data field size, and FC service parameters are shared assumptions across FDLS and FIP login.

## Test/Build Signals

- Build signals come from compiling FDLS and FIP code that uses every packed structure and macro.
- Runtime validation should include FLOGI/PLOGI/SCR/GPN_FT/RSCN/ADISC/PRLI/LOGO exchanges and FIP FLOGI payloads.
- Frame-level debugging through `fnic_debug_dump_fc_frame()` helps confirm SID/DID/type/OXID values generated with this header.
