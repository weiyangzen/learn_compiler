# Research: sources/linux/arch/s390/kernel/cpcmd.c

## Purpose
This file implements the in-kernel helper for sending commands to the z/VM control program via diagnose code 8 and optionally collecting the textual response.

## Important APIs/data structures
The main exported interfaces are `__cpcmd()` and `cpcmd()`. Internal helpers are `diag8_noresponse()` and `diag8_response()`. State is carried in the global `cpcmd_lock` and the fixed EBCDIC command buffer `cpcmd_buf[241]`.

## Control flow
`__cpcmd()` is the core routine: it validates command length, copies the command into the static buffer, converts it to EBCDIC with `ASCEBC`, increments DIAG 0x008 stats, issues either the no-response or response diagnose path, converts any returned text back to ASCII with `EBCASC`, and returns the response length while optionally storing the CP response code. `cpcmd()` wraps `__cpcmd()` with SMP-safe locking and an extra bounce buffer for vmalloc/module-address response buffers that diagnose code 8 cannot target directly.

## Dependencies
It depends on s390 diagnose support, EBCDIC conversion helpers, low-level address translation via `__pa()`, and the per-arch diag statistics path. Generic dependencies include locking, memory allocation, and address classification helpers.

## Integration points
This helper is a kernel-side service used by other s390 code that needs to query or control z/VM CP. It also conceptually aligns with the user-facing VMCP driver, though this file provides the in-kernel callable API.

## Risks
The static command buffer and diagnose interface make locking essential; `__cpcmd()` is explicitly unsafe without external serialization. Response-buffer addressability is another risk, which is why `cpcmd()` special-cases vmalloc/module memory. Command length is hard-capped at 240 bytes.

## Test/build signals
There are no local tests. Runtime validation comes from successful CP command execution on z/VM guests and correct ASCII/EBCDIC round-tripping of responses.
