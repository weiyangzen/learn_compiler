# Research: sources/linux/arch/powerpc/platforms/powernv/copy-paste.h

## Purpose
This header provides tiny inline wrappers around the Power ISA copy/paste instructions used by VAS-style accelerators and memory copy offload paths. It gives C-callable helpers for issuing the raw instructions and decoding paste status.

## Important APIs/Data Structures
- `vas_copy(void *crb, int offset)`: issues the `copy` instruction against a copy request block and offset.
- `vas_paste(void *paste_address, int offset)`: issues the `paste` instruction and returns decoded CR0 status bits.
- No standalone data structures are defined beyond reliance on register and opcode macros from included architecture headers.

## Control Flow
- `vas_copy()` emits a single inline assembly sequence with `PPC_COPY(...)` and returns `0`, leaving error signaling to the architecture contract.
- `vas_paste()` emits `PPC_PASTE(...)`, then captures CR0 with `mfocrf`, masks out the summary overflow bit, and returns the remaining status field.

## Dependencies
- Architecture opcode and register definitions from `<asm/ppc-opcode.h>` and `<asm/reg.h>`.
- CPU support for the underlying PowerISA copy/paste instructions.

## Integration Points
- Intended to be included by higher-level PowerNV or accelerator code that needs direct copy/paste instruction access.
- The returned paste status is a low-level hardware contract consumed by callers that decide whether retry/error handling is needed.

## Risks
- There is no feature probing or fallback in this header; inclusion assumes the surrounding code already knows the CPU supports these instructions.
- `vas_copy()` always returns `0`, so callers cannot infer hardware acceptance from the wrapper alone.
- Assembly constraints and CR0 decoding are architecture specific; misuse outside the intended PowerPC context would be invalid.

## Test/Build Signals
- As a header-only helper, it is validated indirectly through successful compilation of callers.
- The functions are `static inline`, so no object-level build signal exists.
- Runtime correctness depends on executing on hardware that implements the copy/paste instructions.

