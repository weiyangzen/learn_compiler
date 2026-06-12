# Research: sources/linux/arch/m68k/fpsp040/tbldo.S

## Purpose
Defines the 68040 FPSP monadic-dispatch table used to map opcode/stag combinations to the correct software handler, constant loader, or error path. It is a core decode/data file rather than an algorithmic math kernel.

## Important APIs/Data Structures
- Exported symbol: `tblpre`.
- The table is indexed by a 10-bit value derived from opcode and stag bits, as documented in the file header.
- Table entries reference a large set of externally defined handlers such as `ssinh`, `ssin`, `stan`, `stanh`, `setox`, `sint`, `smovcr`, and error/special-case helpers like `serror`, `src_nan`, `szero`, `sinf`.

## Control Flow
- There is no executable control flow beyond table definition; control flow is data-driven.
- Each `.long` entry names the routine that the higher-level decoder should branch to for a particular instruction/state-tag pairing.
- Patterns in the table encode special-case routing: normal inputs go to full kernels, zeros often go to lightweight constant-return helpers, NaNs route to `src_nan`, and illegal stag combinations route to `serror`.

## Dependencies
- Depends entirely on the surrounding FPSP package to provide every referenced symbol.
- Encodes assumptions about opcode numbering, stag encoding, and helper semantics established elsewhere in the package.

## Integration Points
- Consumed by the main unimplemented-instruction execution path, likely via `do_func`, to select the software implementation of an FPU instruction.
- Couples decoder policy to all transcendental and conversion routines in `fpsp040`.
- Any new handler or changed opcode mapping must update this file to stay reachable.

## Risks
- A wrong table entry silently misdispatches operations, often with valid-looking results.
- Because special-case routing is encoded here rather than in code, maintenance errors can break only one stag class while leaving others apparently healthy.
- The table references many external symbols, so link-time completeness matters.

## Test/Build Signals
- No tests or executable logic in the file.
- Linkage itself is a strong build signal: every referenced handler must exist.
- Functional validation should cover representative opcode/stag combinations, especially zero/NaN/denormal classes and any entry that intentionally routes to `serror`.
