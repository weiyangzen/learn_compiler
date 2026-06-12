# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/atom.h

## Purpose
`atom.h` defines the AMD AtomBIOS parser/interpreter interface used by legacy AMDGPU display and initialization paths. It provides constants for BIOS structure offsets, command/data table indices, bytecode argument encodings, interpreter workspace symbols, and the public `atom_context` API.

## Important APIs/Data Structures
`struct card_info` supplies hardware register, memory-controller, and PLL read/write callbacks used by AtomBIOS bytecode. `struct atom_context` stores the BIOS image, command/data table offsets, indirect I/O table, interpreter state, scratch memory, and parsed VBIOS metadata strings. Public functions are `amdgpu_atom_parse()`, `amdgpu_atom_execute_table()`, `amdgpu_atom_asic_init()`, `amdgpu_atom_destroy()`, `amdgpu_atom_parse_data_header()`, and `amdgpu_atom_parse_cmd_header()`. Macros define Atom ROM magic values, table offsets, command IDs, argument kinds, source alignments, workspace pseudo-registers, indirect I/O opcodes, and string lengths.

## Control Flow
Consumers create an `atom_context` by passing a `card_info` and BIOS pointer to `amdgpu_atom_parse()`. They execute command tables by index with `amdgpu_atom_execute_table()`, parse command/data table headers for version-specific parameter selection, and destroy the context at teardown. The implementation includes `atom-types.h`, `atombios.h`, and `ObjectID.h` after declarations so users of `atom.h` also receive AtomBIOS structure definitions.

## Dependencies
The header depends on Linux fixed-width integer types and forward-declares `struct drm_device`. It requires callers to provide hardware access callbacks through `struct card_info`; the implementation depends on DRM and AMDGPU core helpers.

## Integration Points
Display code such as `atombios_crtc.c`, `atombios_dp.c`, and encoder helpers builds command-specific parameter blocks and calls `amdgpu_atom_execute_table()`. ASIC initialization uses the Atom `Init` command through `amdgpu_atom_asic_init()`. BIOS parsing feeds VBIOS metadata into driver logs and display capability tables.

## Risks
Most constants are ABI offsets into firmware-provided ROM data; incorrect values break parsing or bytecode execution. The `scratch` region is externally allocated and sized, and the interpreter must guard accesses. The callbacks can perform direct hardware register writes, so malformed tables or wrong command indices can affect hardware state.

## Test/Build Signals
Build signals include successful inclusion with generated AtomBIOS type headers. Runtime signals include valid BIOS magic parsing, successful command/data header queries, successful execution of display and ASIC init command tables, and sane VBIOS metadata in driver logs.
