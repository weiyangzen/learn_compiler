# Research: sources/linux/arch/x86/boot/compressed/idt_64.c

## Purpose
This file builds and loads the early 64-bit boot IDT used by the decompressor, with separate first-stage and second-stage setups to support page faults, NMIs, and encrypted-guest `#VC` handling.

## Important APIs/Data Structures
- Public functions: `load_stage1_idt()`, `load_stage2_idt()`, and `cleanup_exception_handling()`.
- Internal helpers: `set_idt_entry()` and `load_boot_idt()`.
- Data structures manipulated are `gate_desc` entries in the `boot_idt` array and `boot_idt_desc`.

## Control Flow
- `load_stage1_idt()` points `boot_idt_desc` at `boot_idt`, optionally installs the stage-1 `#VC` handler for encrypted guests, and executes `lidt`.
- `load_stage2_idt()` installs the page-fault handler, NMI handler, and either a stage-2 `#VC` handler or a null `#VC` entry depending on guest detection, then reloads the IDT.
- `cleanup_exception_handling()` shuts down GHCB state, then loads a null IDT descriptor to disable early exception handling before the final kernel transition.

## Dependencies
- Depends on trap-number headers, segment constants, `misc.h`, and encryption-related globals like `sev_status`.
- Handler entry points are defined in `idt_handlers_64.S`.

## Integration Points
- `head_64.S` invokes stage-1 setup before early encrypted-guest probing and stage-2 setup before identity-map growth and decompression.
- `ident_map_64.c` relies on the stage-2 page-fault handler being installed.

## Risks
- The two-stage design exists for real initialization-order reasons. Collapsing it would reintroduce dependency loops between page-fault handling and GHCB setup.
- Loading a null IDT at cleanup is intentional; any late use of early handlers after this point would fault catastrophically.

## Test/Build Signals
- Build signal is successful linkage with matching handler symbols from `idt_handlers_64.S`.
- Runtime signals include recoverable decompressor page faults, NMI tolerance, and correct `#VC` handling on SEV-ES/SNP guests.
