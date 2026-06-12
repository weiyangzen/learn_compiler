# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_lrc_layout.h

## Purpose
This header documents dword indexes within the logical ring context image used by Xe engine context setup and save/restore state programming.

## Important APIs/Data Structures
The public surface is a set of context layout constants such as `CTX_CONTEXT_CONTROL`, `CTX_RING_HEAD`, `CTX_RING_TAIL`, `CTX_RING_START`, `CTX_RING_CTL`, `CTX_BB_PER_CTX_PTR`, `CTX_PDP0_UDW`, `CTX_INT_MASK_ENABLE_REG`, `CTX_INT_STATUS_REPORT_PTR`, and `CTX_LRI_INHIBIT`.

## Control Flow
There are no functions. Code that builds or patches an LRC image indexes into the context buffer with these constants to place register values and LRI payloads.

## Dependencies
The file has no includes and depends only on consumers interpreting the numeric indexes consistently with the hardware LRC layout.

## Integration Points
It integrates with context image creation, ring state programming, per-context interrupt reporting setup, page directory pointer programming, and context inhibit/mask controls.

## Risks
The constants are offset-derived and include `+ 1` adjustments for many entries; off-by-one edits would corrupt adjacent context fields. The file does not enforce buffer bounds, so caller-side layout validation is important.

## Test/Build Signals
Build coverage is from any LRC construction code. Runtime signals are successful context submission, correct ring head/tail behavior, and interrupt state reporting from contexts.
