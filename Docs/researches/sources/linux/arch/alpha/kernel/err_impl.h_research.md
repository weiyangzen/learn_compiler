# Research: sources/linux/arch/alpha/kernel/err_impl.h

## Purpose
This header centralizes the internal contracts for Alpha error-handling implementation files. It defines the registration node types, helper macros for bitfield extraction, and cross-file declarations for generic and platform-specific machine-check routines.

## Important APIs/Data Structures
- `struct el_subpacket_annotation`: linked-list node describing one class/type/revision annotation table.
- `struct el_subpacket_handler`: linked-list node binding one packet class to a handler callback.
- Macros `SUBPACKET_ANNOTATION()` and `SUBPACKET_HANDLER_INIT()`: convenience initializers used in EV7/Titan code.
- Bitfield helpers `EXTRACT(u, f)` and `GEN_MASK(f)`: shared decode macros for status-register parsing.
- External declarations for `err_common.c`, `err_ev6.c`, `err_ev7.c`, `err_marvel.c`, and `err_titan.c` entry points.

## Control Flow
The header does not implement control flow directly, but it defines the callback and registration shapes used by `err_common.c` to traverse packet streams. Platform files allocate static annotation/handler nodes with these macros, register them during init, and rely on the declared helper APIs when a machine-check path wants to print, annotate, or recursively parse logout data.

## Dependencies
- Includes `<asm/mce.h>` for machine-check structures and disposition constants.
- Forward-declares `union el_timestamp`, `struct el_subpacket`, and `struct ev7_lf_subpackets` to avoid pulling large headers into every implementation unit.

## Integration Points
- Shared by all files in this Alpha error-handling subset.
- Provides the only common declaration site for cross-calling between generic parser code and platform-specific handlers.
- The `EXTRACT`/`GEN_MASK` macros are heavily reused in EV6, Marvel, and Titan bitfield decoding.

## Risks
- Because this header defines internal list-node layouts, any ABI mismatch between declaration and implementation would corrupt parser registration.
- `EXTRACT`/`GEN_MASK` assume the conventional `__S` and `__M` macro naming pattern; decode macros that diverge from that convention will fail at compile time.
- It has no include guard in the visible snippet, so it relies on inclusion discipline or surrounding headers/build structure.

## Test/Build Signals
- Build signals: if any cross-file error handler signature or helper declaration drifts, Alpha error files will fail to compile or warn.
- Runtime signals are indirect: broken registration structures or bad `EXTRACT` usage manifest as bad error decoding, null handler traversals, or malformed annotations.
- No tests exist in the header; correctness is exercised by the entire Alpha machine-check stack.
