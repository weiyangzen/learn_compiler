# Research: sources/llvm-project/libunwind/src/DwarfParser.hpp

## Purpose

`DwarfParser.hpp` parses DWARF call frame information records from `.eh_frame` style data. It decodes CIE and FDE metadata, finds an FDE covering a program counter by scanning an unwind section, and interprets CFI opcodes into a compact `PrologInfo` description that `DwarfInstructions.hpp` can use to restore a caller frame.

## Important APIs/Data Structures

- `template <typename A> class CFI_Parser`: address-space-parameterized parser.
- `CIE_Info`: stores CIE bounds, instruction address, pointer encodings, LSDA/personality encodings and values, code/data alignment, signal-frame flag, augmentation-data flag, return-address register, and AArch64 augmentation state.
- `FDE_Info`: stores FDE bounds, instruction address, PC range, and LSDA pointer.
- `RegisterSavedWhere`: enum for register states such as unused, undefined, CFA-relative, SPARC64 CFA-decrypt, offset-from-CFA value, in another register, at expression, or expression value.
- `RegisterLocation`: per-register location plus original-state bookkeeping.
- `PrologInfo`: output frame layout, including CFA rule, extra argument size, saved-register table, and AArch64 pointer-auth diversifier.
- `RememberStack` and `PrologInfoStackEntry`: implement `DW_CFA_remember_state` / `DW_CFA_restore_state` without depending on standard heap allocation.
- Public parser functions: `findFDE`, `decodeFDE`, `parseFDEInstructions`, and `parseCIE`.

## Control Flow

`decodeFDE` starts at a candidate FDE, decodes 32-bit or extended 64-bit record length, rejects zero-length terminators and CIE records, locates or validates the associated CIE, decodes the PC start/range using CIE encodings, reads augmentation data including optional LSDA, and fills `FDE_Info`.

`findFDE` linearly scans an `.eh_frame` section or starts at an FDE hint. It skips CIEs, validates each FDE's CIE pointer against the section bounds, parses the CIE, decodes the FDE PC range, and returns the first FDE whose range contains the target PC.

`parseCIE` initializes default CIE fields, validates the CIE ID and version, reads the augmentation string, code/data alignment, and return-address register, then processes recognized augmentation letters. `z` marks FDE augmentation data, `P` reads personality encoding and pointer, `L` reads LSDA encoding, `R` reads FDE pointer encoding, `S` marks signal frames, and AArch64-specific `B`/`G` record B-key signing and MTE-tagged frames.

`parseFDEInstructions` runs both CIE and FDE instruction streams. The CIE stream is processed with an effectively unbounded PC offset; the FDE stream stops once the interpreted code offset reaches the target PC offset. It updates `PrologInfo` for CFA rules and register rules, handles remember/restore state, validates register numbers against `kMaxRegisterNumber`, and returns false for malformed or unsupported CFA opcodes.

## Dependencies

- Includes `libunwind.h`, `dwarf2.h`, `Registers.hpp`, and `config.h`.
- Uses address-space methods for endian-safe memory and encoded pointer reads: `get8`, `get16`, `get32`, `get64`, `getEncodedP`, `getULEB128`, and `getSLEB128`.
- Uses `_LIBUNWIND_HIGHEST_DWARF_REGISTER` and per-architecture constants from `Registers.hpp`/libunwind headers.
- Uses `_LIBUNWIND_REMEMBER_ALLOC` and `_LIBUNWIND_REMEMBER_FREE` for remember-state storage.
- Uses optional AArch64 pointer-authentication support from `<ptrauth.h>` under `_LIBUNWIND_TARGET_AARCH64_AUTHENTICATED_UNWINDING`.

## Integration Points

- Supplies `DwarfInstructions.hpp` with parsed FDE/CIE data and computed `PrologInfo`.
- Can be called directly by section-scanning unwind logic when `.eh_frame_hdr` is unavailable or insufficient.
- `EHHeaderParser.hpp` delegates to `decodeFDE` after locating an FDE through the binary-search table.
- The CIE personality and LSDA fields are consumed by exception-handling personality lookup outside this file.
- The AArch64 augmentation flags and `ptrAuthDiversifier` connect DWARF parsing to return-address authentication during stepping.

## Risks

- Section scanning in `findFDE` is linear and depends on correct section length or `SIZE_MAX` handling.
- Several malformed inputs return false or error strings, but pointer and instruction reads trust the address-space implementation to enforce bounds.
- `PrologInfo` lazy initialization requires mutation through the provided helper methods when saving register initial state.
- Unknown CIE augmentation letters are ignored; this is forward-compatible but can hide producer changes that need unwind semantics.
- `DW_CFA_val_offset` and `DW_CFA_val_expression` are parsed into `kRegisterOffsetFromCFA`/`kRegisterIsExpression`, but downstream restore support may be partial for non-general registers.
- AArch64 personality pointer re-signing is sensitive to ABI and ptrauth schema assumptions.

## Test/Build Signals

- Parser tests should cover short and extended CFI record lengths, zero terminators, malformed CIE IDs, unsupported versions, bad CIE pointers, and FDE ranges on boundary PCs.
- CFI opcode tests should cover CFA register/offset/expression rules, save/restore, remember/restore state, signed-factor opcodes, compact primary opcodes, GNU extensions, and AArch64/SPARC shared opcode behavior.
- Exception-handling tests should verify augmentation parsing for `zPLRS` and AArch64 `B`/`G` where applicable.
- Build signals require target-matrix compilation because many opcode paths are enabled only for AArch64, SPARC, SPARC64, or authenticated unwinding.
