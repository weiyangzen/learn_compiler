# Research: sources/libunwind/include/tdep-arm/ex_tables.h

## Purpose
Declares ARM exception-table decoding interfaces for EHABI-style unwind data, complementing DWARF-based unwinding in ARM builds.

## Important APIs/Data Structures
- `arm_exbuf_cmd_t` enumerates decoded unwind commands such as data push/pop, register pop, VFP pop, and refusal/reserved cases.
- `struct arm_exbuf_data` packages a decoded command and its associated `uint32_t data`.
- Public entry points are declared through `UNW_OBJ(...)` names:
  - `arm_exidx_extract`
  - `arm_exidx_decode`
  - `arm_exidx_apply_cmd`

## Control Flow
- `arm_exidx_extract` is expected to pull raw bytes from an exception-index entry.
- `arm_exidx_decode` interprets the compact EHABI byte stream into commands.
- `arm_exidx_apply_cmd` applies a decoded command to a `dwarf_cursor`.
This header only declares the flow; implementations live elsewhere.

## Dependencies
- Requires `struct dwarf_cursor`, `uint8_t`, `uint32_t`, and the `UNW_OBJ` name-mangling macro.

## Integration Points
- Included by `tdep-arm/libunwind_i.h`.
- Allows ARM unwind lookup code to bridge from `.ARM.exidx` data into the generic cursor model.

## Risks
- Compact unwind decoding is highly format-sensitive; any mismatch between command definitions and implementation behavior will corrupt unwind state.
- Reserved/refused commands need careful handling to avoid unwinding past unsupported frames.

## Test/Build Signals
- Build signal: ARM unwind sources compile with these declarations in place.
- Runtime signal: EHABI-backed unwinding through `.ARM.exidx` data correctly updates SP, registers, and frame termination state.
