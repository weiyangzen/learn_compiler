# Research: sources/linux/sound/firewire/fcp.h

## Purpose

Declares the public FCP/AV/C helper API used by FireWire audio drivers.

## Important APIs and Data Structures

Defines `AVC_PLUG_INFO_BUF_BYTES`, `enum avc_general_plug_dir`, and prototypes for generic signal-format, plug-info, transaction, and bus-reset functions.

## Control Flow

The header has no runtime flow; it provides the compile-time contract that maps AV/C plug direction and command buffers to implementation in `fcp.c`.

## Dependencies

Depends on a forward declaration of `struct fw_unit` and kernel integer types made available by including contexts.

## Integration Points

Integrates shared AV/C helpers with drivers without exposing `struct fcp_transaction` internals or the response handler.

## Risks

Prototype changes affect any driver using FCP helpers. The small plug-direction enum must match the command construction logic in `fcp.c`.

## Test and Build Signals

Build signals are successful compilation of FCP users and exported symbol declarations matching implementation signatures.
