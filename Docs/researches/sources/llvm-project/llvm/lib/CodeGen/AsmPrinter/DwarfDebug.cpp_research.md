# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfDebug.cpp

Source group: `group-006272-c6e35aab772c`
Grouped report: `Docs/researches/groups/group-006272-c6e35aab772c_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfDebug.cpp`
Purpose: main implementation of LLVM’s DWARF debug emitter in `AsmPrinter`. It translates IR/MIR debug metadata plus machine-level layout into `.debug_info`, loc/range lists, line tables, pub/accel tables, macros, split-DWARF artifacts, and call-site info.

Important symbols/configuration:
- Many hidden `cl::opt`s gate behavior: range base specifiers, aranges, type units, split-DWARF cross-CU refs, unknown location policy, accelerator table kind, inline strings, ranges section suppression, section-as-reference mode, GNU macro format, `DW_OP_convert`, linkage-name policy, DWARF v5 address minimization, and key-instruction handling.
- `DwarfDebug::DwarfDebug` resolves debugger tuning (`GDB`/`LLDB`/`SCE`/`DBX`), DWARF version/format, split-DWARF mode, accel table kind, TLS opcode choice, string-offset table mode, entry-value emission, macro format, and address minimization.
- Variable location machinery centers on `DbgValueLoc`, `Loc::Single/MMI/EntryValue`, `DebugLocStream`, and `buildLocationList`.
- Call-site support is implemented by `collectCallSiteParameters`, `interpretValues`, and `constructCallSiteEntryDIEs`.
- Line-table behavior is driven by `beginInstruction`, `findPrologueEndLoc`, `computeKeyInstructions`, and `findForceIsStmtInstrs`.

Dependencies:
- Heavy coupling to `AsmPrinter`, `MCStreamer`, `DwarfCompileUnit`/`DwarfUnit`/`DwarfFile`, `LexicalScopes`, `DbgValueHistoryMap`, `DI*` metadata, and target hooks via `TargetInstrInfo`, `TargetRegisterInfo`, and `TargetLowering`.
- Uses `AddressPool`, `DIEHash`, `DWARFExpression` parsing, `MD5`, and `Triple`/object-format checks.

Integration role:
- `beginModule` seeds CUs, string/range/location table bases, and force-emitted retained types/enums.
- `beginFunctionImpl` initializes per-function line/debug state; `endFunctionImpl` collects entities, ranges, abstract scopes, call-site DIEs, and subprogram DIEs.
- `endModule` finalizes CU metadata and emits all DWARF sections in dependency order.

Risks:
- Extensive version- and consumer-specific branching; behavior differs materially across DWARF v2/v3/v4/v5, Mach-O/ELF/XCOFF/Wasm, and split vs non-split DWARF.
- Several paths intentionally drop debug info when unsupported or ambiguous: oversized loc entries, unhandled implicit-pointer loclists, missing scopes, multi-register complexity, conflicting fragment kinds.
- Call-site parameter interpretation assumes target `describeLoadedValue` quality and sometimes assumes compatible caller/callee calling conventions.
- Assertions encode layout invariants around delay slots, bundles, scope dominance, fragment ordering, and label placement.

Study notes:
- The file is best read in layers: constructor/config, CU lifecycle, function/entity collection, line-table logic, loclist/rnglist emission, macro emission, split-DWARF/type-unit paths, accelerator/pubnames emission.
- The densest logic is around location-list coalescing and `is_stmt` selection; both are correctness-sensitive and highly target/debugger dependent.
