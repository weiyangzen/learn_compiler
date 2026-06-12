# Research: sources/linux/fs/dlm/util.h

## Purpose
This header declares DLM errno conversion helpers.

## Important APIs/Data Structures
It exposes `to_dlm_errno()` for local-to-wire conversion and `from_dlm_errno()` for wire-to-local conversion.

## Control Flow
There is no header flow. Callers convert error codes before serializing or after reading protocol fields.

## Dependencies
It depends on the implementation in `util.c` and kernel errno definitions in includers.

## Integration Points
DLM message send/receive and logging paths include this header when stable errno translation is needed.

## Risks
Skipping these helpers for normalized errors can create cross-architecture protocol mismatches.

## Test/Build Signals
Build signals include matching prototypes. Runtime signals include portable interpretation of selected negative error codes in DLM messages.
