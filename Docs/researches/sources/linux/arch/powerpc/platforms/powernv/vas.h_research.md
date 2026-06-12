# Research: sources/linux/arch/powerpc/platforms/powernv/vas.h

## Purpose
This header is the internal contract for the PowerNV VAS implementation. It describes the hardware register layout, window and instance software state, fault-FIFO conventions, and the helper APIs shared across the PowerNV VAS source files.

## Important APIs/Data Structures
- Register-offset and bitfield macros such as `VAS_LPID_OFFSET`, `VAS_WINCTL_OPEN`, and `VAS_TX_WCREDS_MAX`.
- `struct vas_instance`, which owns per-chip window tables, IRQ/fault state, BAR addresses, and debugfs metadata.
- `struct pnv_vas_window`, which represents one send or receive window and its mapped resources.
- `struct vas_winctx`, the software container used to materialize hardware window-context registers.
- Inline helpers such as `write_hvwc_reg()`, `read_hvwc_reg()`, `encode_pswid()`, and `decode_pswid()`.

## Control Flow
The header contains no top-level execution path, but it shapes the subsystem's control flow. `vas.c` fills `struct vas_instance`, `vas-window.c` populates `struct pnv_vas_window` and `struct vas_winctx`, `vas-fault.c` relies on the FIFO-invalid markers and PSWID helpers, and `vas-debug.c` uses the register-name expansion macros to dump hardware state.

The PSWID encoding helpers are especially important because they allow the fault path to recover a window identity from hardware-provided metadata without extra lookup tables beyond the per-instance `windows[]` array.

## Dependencies
- Includes the generic VAS ABI from `<asm/vas.h>`.
- Depends on Linux core types, IO helpers, IDA, and mutex support.
- Assumes PowerPC bitfield macros such as `PPC_BITMASK()` and `SET_FIELD()/GET_FIELD()` are available through included headers.

## Integration Points
- Shared by all PowerNV VAS implementation files.
- Declares all cross-file helpers for fault handling, debugfs setup, paste-address calculation, and window lookup.
- Encodes the window-context register ABI between software and Power9 VAS hardware.

## Risks
- The header is large and hardware-specific; any inconsistency between these offsets and the actual workbook or silicon behavior would corrupt the entire subsystem.
- `encode_pswid()` hardcodes a bit layout assumption that must stay aligned with all decoding users.
- The `windows[VAS_WINDOWS_PER_CHIP]` table is large and relies on careful lifetime management elsewhere.

## Test/Build Signals
- The number of PowerNV VAS source files including this header is itself a strong signal that it is the subsystem hub.
- Register dump and window-programming code use the `VREG()` macro family directly, so build errors here would cascade immediately.
- Constants such as `FIFO_INVALID_ENTRY` and `CCW0_INVALID` are consumed by the threaded fault handler and define observable runtime behavior.
