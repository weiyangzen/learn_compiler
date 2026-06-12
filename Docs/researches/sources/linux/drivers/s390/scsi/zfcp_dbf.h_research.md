# Research: sources/linux/drivers/s390/scsi/zfcp_dbf.h

## Purpose

`zfcp_dbf.h` defines the debug feature record formats and inline trace helpers for the zfcp SCSI over Fibre Channel driver. It centralizes the typed payloads written to the recovery, HBA, SAN, SCSI, and raw payload debug areas so the implementation files can emit consistent diagnostics for ERP, FSF, FC, and SCSI events.

## Important APIs and Data Structures

The main container is `struct zfcp_dbf`, which owns five `debug_info_t` trace areas, per-area spinlocks, and preallocated record buffers. Recovery records use `struct zfcp_dbf_rec` with `struct zfcp_dbf_rec_trigger` and `struct zfcp_dbf_rec_running` variants. HBA records use `struct zfcp_dbf_hba` with response, unsolicited status, bit error, and FC Endpoint Security variants. SAN and SCSI traces are represented by `struct zfcp_dbf_san`, `struct zfcp_dbf_scsi`, and `struct zfcp_dbf_pay`.

Inline helpers include `zfcp_dbf_hba_fsf_response()`, `zfcp_dbf_scsi_result()`, `zfcp_dbf_scsi_fail_send()`, `zfcp_dbf_scsi_abort()`, `zfcp_dbf_scsi_devreset()`, and `zfcp_dbf_scsi_nullcmnd()`. They classify trace severity and delegate the actual record emission to external functions declared in `zfcp_ext.h`.

## Control Flow

The header does not drive hardware behavior directly. It provides classification logic used by completion paths. `zfcp_dbf_hba_fsf_response()` inspects FSF request status, protocol status, FSF status, QTCB command, and QTCB log length to choose a tag and debug level. `zfcp_dbf_hba_fsf_resp_suppress()` demotes benign FCP residual-under responses with good SCSI status. SCSI helpers fetch the adapter through `scsi_cmnd` or `scsi_device` host data, check whether the debug level is enabled, then call `zfcp_dbf_scsi_common()`.

## Dependencies

This header depends on SCSI FCP definitions, the FSF protocol structures from `zfcp_fsf.h`, shared zfcp objects from `zfcp_def.h`, and external debug writer declarations from `zfcp_ext.h`. It also relies on Linux debug feature APIs such as `debug_info_t` and `debug_level_enabled()`.

## Integration Points

FSF completions in `zfcp_fsf.c` call HBA response and SCSI result trace helpers. ERP code calls recovery tracing functions whose record layouts are defined here. FC ELS and CT request paths use SAN tracing. The packed record structures are part of the kernel debugfs/debug feature ABI for zfcp diagnostics, so field sizes and tag lengths are integration-sensitive.

## Risks

The record layouts are packed and size-sensitive; changing fields can break tooling that decodes zfcp debug records. Several ERP action and step values must fit into small record fields, so enum expansion has ABI consequences. The inline helpers assume valid adapter debug areas and valid `hostdata[0]` pointers. Trace suppression must stay conservative because over-suppression can hide hardware or transport failures.

## Test and Build Signals

Build signals include successful compilation against SCSI, FSF, and debug feature types, plus no packed-structure alignment warnings. Runtime signals are presence of expected zfcp debug records for FSF completions, ERP actions, SAN requests, SCSI completions, aborts, and device resets. Error-path testing should confirm severe FSF and SCSI failures appear at low debug levels while benign residual-under responses are only visible at higher verbosity.
