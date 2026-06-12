# Research: sources/linux/drivers/gpu/drm/radeon/atom.h

## Purpose

`atom.h` defines the public interface and shared constants for the Radeon AtomBIOS parser and executor. It describes the BIOS magic values, master table offsets, command IDs, operand encodings, workspace registers, indirect I/O opcodes, I/O modes, driver callback interface, and global AtomBIOS interpreter context.

The header is the contract between `atom.c` and the rest of the Radeon DRM driver. It exposes parsing, execution, initialization, scratch allocation, table-header parsing, destruction, and hardware I2C helper entry points.

## Important APIs/Data Structures

`struct card_info` is the hardware callback table supplied by the Radeon driver. It stores the owning `drm_device` and function pointers for register, I/O register, memory-controller, and PLL reads/writes.

`struct atom_context` is the persistent interpreter state. It stores the `card_info`, execution and scratch mutexes, BIOS image pointer, command/data table bases, indirect I/O index table, current data block, scratch framebuffer base, division/multiplication result registers, I/O attributes, register block base, shift value, comparison flags, current I/O mode, and scratch buffer metadata.

The exported executor and lifecycle APIs are:

`atom_parse(struct card_info *, void *)` creates an AtomBIOS context from a BIOS image.

`atom_execute_table(struct atom_context *, int, uint32_t *, int)` executes a command table with scratch serialization.

`atom_execute_table_scratch_unlocked(struct atom_context *, int, uint32_t *, int)` executes a command table while assuming the caller already handles scratch serialization.

`atom_asic_init(struct atom_context *)` runs firmware initialization.

`atom_destroy(struct atom_context *)` releases the context and IIO index.

`atom_parse_data_header(...)` and `atom_parse_cmd_header(...)` read table metadata.

`atom_allocate_fb_scratch(struct atom_context *)` allocates the scratch area used by firmware FB-window operations.

The header also declares `radeon_atom_hw_i2c_xfer` and `radeon_atom_hw_i2c_func`, which connect AtomBIOS-backed I2C behavior to Linux I2C adapter operations.

## Control Flow

This header has no executable control flow beyond declarations and preprocessor definitions. It shapes control flow by assigning stable numeric meanings to AtomBIOS command table IDs, operand kinds, operand alignments, workspace pseudo-registers, IIO opcodes, and I/O modes.

The intended runtime flow is: create a `card_info`, parse a BIOS image with `atom_parse`, optionally allocate scratch storage, execute command tables through `atom_execute_table` or initialization through `atom_asic_init`, query table headers as needed, then release resources with `atom_destroy`.

The include order matters. The guard first defines core constants and structures, declares APIs, then includes `atom-types.h`, `atombios.h`, and `ObjectID.h` so consumers of `atom.h` also see AtomBIOS structure and object definitions.

## Dependencies

The header directly depends on Linux mutex and type definitions through `<linux/mutex.h>` and `<linux/types.h>`. It forward-declares `struct i2c_msg` and `struct i2c_adapter` to avoid requiring full I2C headers for the function prototypes.

It depends on DRM through the `struct drm_device *dev` member in `struct card_info`; the full type is expected to be declared by included or prior headers in real build contexts.

It includes local AtomBIOS definition headers: `atom-types.h`, `atombios.h`, and `ObjectID.h`. Those supply fixed firmware structures, table IDs, and object identifiers consumed by parser/executor users.

The declarations depend on the implementation in `atom.c` for lifecycle, execution, table parsing, and scratch allocation. The I2C declarations are implemented elsewhere in the Radeon AtomBIOS support code.

## Integration Points

Radeon device code integrates through `struct card_info`: it binds driver-specific MMIO, I/O register, MC, and PLL accessors to the generic AtomBIOS interpreter.

Command execution integrates through the table index constants and command IDs such as `ATOM_CMD_INIT`, `ATOM_CMD_SETSCLK`, `ATOM_CMD_SETMCLK`, `ATOM_CMD_SETPCLK`, and `ATOM_CMD_SPDFANCNTL`.

Data parsing integrates through offsets such as `ATOM_DATA_FWI_PTR`, `ATOM_DATA_IIO_PTR`, and firmware information fields for default and maximum clocks.

The workspace pseudo-register constants (`ATOM_WS_QUOTIENT`, `ATOM_WS_REMAINDER`, `ATOM_WS_DATAPTR`, `ATOM_WS_SHIFT`, `ATOM_WS_OR_MASK`, `ATOM_WS_AND_MASK`, `ATOM_WS_FB_WINDOW`, `ATOM_WS_ATTRIBUTES`, `ATOM_WS_REGPTR`) define the shared ABI between AtomBIOS bytecode and the interpreter state fields.

The I2C prototypes expose hardware-I2C support to Linux I2C adapter setup code while keeping the AtomBIOS interface declarations centralized.

## Risks

The callback table in `struct card_info` is mandatory for many interpreter operations, but the header does not encode nullability or initialization guarantees. Missing callbacks would fail at runtime when bytecode touches the corresponding operand type.

`struct atom_context` exposes mutable interpreter internals. External code can theoretically alter fields that are normally managed by the executor, so callers should treat most fields as implementation state despite their public visibility.

Constants in this header are firmware ABI values. Changing them would break command/data table decoding, opcode dispatch, operand alignment, or workspace register behavior.

The header mixes public lifecycle APIs with low-level interpreter state. This makes integration straightforward but increases coupling between Radeon driver code and the interpreter's internal representation.

`atom_execute_table_scratch_unlocked` is easy to misuse because its name only documents one lock assumption. Callers must understand scratch serialization and the executor's separate internal mutex behavior before using it.

## Test/Build Signals

Build signals include successful inclusion from Radeon AtomBIOS users with no duplicate definitions, correct visibility of Linux mutex/types, and callback signatures matching the implementation in `atom.c`.

Static integration checks should confirm that command IDs, table offsets, operand constants, and IIO opcode values remain aligned with the AtomBIOS headers included at the end of this file.

Runtime signals include successful construction of `atom_context` through `atom_parse`, command execution through `atom_execute_table`, scratch allocation through `atom_allocate_fb_scratch`, and table-header queries returning expected firmware revisions and offsets on known Radeon BIOS images.

Driver-level validation should exercise all callback families in `struct card_info`, including register, I/O register, memory-controller, and PLL access, because the header's type contract cannot verify that the supplied callbacks operate on the correct hardware address spaces.
