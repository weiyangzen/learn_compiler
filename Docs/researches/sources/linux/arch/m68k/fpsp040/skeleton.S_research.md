# Research: sources/linux/arch/m68k/fpsp040/skeleton.S
## Purpose
`skeleton.S` is the OS-facing trap glue for the FPSP package as adapted to Linux. It provides exception-vector entry points that jump into FPSP emulation handlers where needed, and it supplies representative `real_*` exception handlers that clear pending bits and forward to the kernel trap path.

## Important APIs/Data Structures
Public labels include vector entries such as `dz`, `inex`, `ovfl`, `unfl`, `snan`, `operr`, and their matching `real_*` handlers. The file includes Linux assembly headers `<linux/linkage.h>`, `<asm/entry.h>`, and `<asm/asm-offsets.h>`, as well as `fpsp.h`. It uses FPSP frame fields `E_BYTE`, `FPR_DIRTY_BITS`, `CMDREG1B`, `USER_DA`, and `VER_40`, plus Linux macros `SAVE_ALL_INT`, `GET_CURRENT`, and the C helper `trap_c`.

## Control Flow
Each visible vector either jumps directly to an FPSP handler (`ovfl -> fpsp_ovfl`, `unfl -> fpsp_unfl`, `snan -> fpsp_snan`, `operr -> fpsp_operr`) or immediately handles always-real cases (`dz`, `real_dz`). The `inex` path includes a specific workaround for Motorola bug 1232 on version `$40` parts: if an apparent inexact exception is really a deferred `snan`, `ovfl`, or `unfl`, it unwinds and redirects to the correct handler. `real_*` handlers typically create a local FPSP frame, clear `E1`/`E3` bits as appropriate, restore the fsave frame, then switch into the Linux integer save/trap path via `trap_c` and `ret_from_exception`.

## Dependencies
The file imports `b1238_fix` and relies on external FPSP handlers such as `fpsp_ovfl`, `fpsp_unfl`, `fpsp_snan`, and `fpsp_operr`. It also depends on Linux exception-entry macros and `trap_c`, making it the main platform-specific object in this subset.

## Integration Points
This file sits at the boundary between Linux exception vectors and the Motorola FPSP code. It preserves/restores FPSP state using the standard `fpsp.h` prologue layout, hands off to FPSP emulation when software completion is possible, and re-enters the normal Linux trap flow when a real exception must be reported.

## Risks
Because this is the architecture/OS glue, any mismatch with Linux exception-frame expectations or FPSP save conventions is fatal. The bug-workaround logic is especially fragile because it inspects hardware versioning and pending bits before redirecting control flow. The file also mixes two conventions: FPSP local-frame management and Linux `SAVE_ALL_INT` trap entry.

## Test/Build Signals
The comments explicitly mark this file as system dependent and explain how to place FPSP handlers versus `real_*` handlers in the exception table. The Linux-specific includes and macros are strong build signals, as is the note that it was modified for Linux 1.3.x. No dedicated test harness is present.
