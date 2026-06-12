# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/atom.c

## Purpose
`atom.c` implements the AtomBIOS parser and bytecode interpreter for AMDGPU. It validates BIOS images, indexes command/data/indirect-I/O tables, extracts VBIOS metadata, executes Atom command tables, and provides helpers for command/data table header parsing.

## Important APIs/Data Structures
The public API is `amdgpu_atom_parse()`, `amdgpu_atom_execute_table()`, `amdgpu_atom_asic_init()`, `amdgpu_atom_destroy()`, `amdgpu_atom_parse_data_header()`, and `amdgpu_atom_parse_cmd_header()`. Internal `atom_exec_context` carries command execution state, parameter space, workspace, starting offset, jump-loop tracking, and abort flag. `opcode_table` maps Atom opcodes to operation handlers and argument classes. Helper tables translate argument masks, shifts, destination alignments, default destinations, and indirect-I/O instruction lengths.

## Control Flow
Parsing validates BIOS, ATI, and ATOM magic strings, records command/data table offsets, indexes indirect-I/O methods, reads firmware revision and VBIOS metadata, logs the metadata, and returns a context. Table execution locks the context mutex, resets interpreter state, allocates workspace for the command, then loops over opcodes until EOT, invalid opcode, or abort. Source/destination helpers decode register, parameter-space, workspace, framebuffer scratch, immediate, PLL, and memory-controller operands. Operations implement arithmetic, bitwise, moves, masks, comparisons, jumps with loop timeout, table calls, delays, port/register-block setup, data-block selection, and selected unimplemented opcodes. ASIC init reads default SCLK/MCLK from firmware info and executes the Init command if present.

## Dependencies
The implementation depends on Linux memory/string/scheduling helpers, unaligned access helpers, DRM utilities, `atomfirmware.h`, `atom.h`, `atom-names.h`, `atom-bits.h`, and `amdgpu.h`. It relies on `struct card_info` callbacks for actual MMIO, PLL, and MC access and uses `adev->mode_info.atom_context->scratch` for some callers.

## Integration Points
Legacy display and encoder code call Atom command tables through this interpreter for CRTC timing, PLL programming, DP AUX, transmitter setup, and display power actions. ASIC initialization can run firmware Init tables. Header-parsing helpers let callers adapt to firmware revision/content revision combinations before building table-specific arguments.

## Risks
The interpreter executes firmware-provided bytecode that can write hardware registers; validation is limited to table presence, basic bounds in some scratch accesses, and a jump-loop timeout. Some opcodes are unimplemented and only log, which may matter for unsupported BIOS tables. Parameter-space and workspace bounds are checked for direct PS/WS access, but the BIOS image itself is trusted for many offsets. Long delays or malformed loops can still affect probe/modeset timing until timeout triggers.

## Test/Build Signals
Build signals include successful compilation with AtomBIOS structure headers and AMDGPU callbacks. Runtime signals include valid VBIOS parsing, no "Invalid BIOS/ATI/ATOM magic" logs, correct VBIOS info output, successful `amdgpu_atom_asic_init()` where supported, successful display command execution, and absence of "atombios stuck in loop" or PS/WS/scratch out-of-range errors.
