# Research: sources/linux/drivers/clk/berlin/common.h

## Purpose
Provides the minimal shared gate-description struct used by Berlin SoC integration files.

## Important APIs/Data Structures
- `struct berlin2_gate_data` with `name`, `parent_name`, `bit_idx`, and optional CCF `flags`.

## Control Flow
No runtime logic. SoC setup files build arrays of `berlin2_gate_data` and feed them to `clk_hw_register_gate()`.

## Dependencies
- Consumed by `bg2.c` and `bg2q.c`.

## Integration Points
- Standardizes how Berlin top-level code lists gate clocks and their parent relationships.

## Risks
- The struct is intentionally tiny, so any gate behavior beyond a single enable bit must be handled outside this shared header.

## Test/Build Signals
- Header-level build dependency only.
- No tests or runtime behavior on its own.
