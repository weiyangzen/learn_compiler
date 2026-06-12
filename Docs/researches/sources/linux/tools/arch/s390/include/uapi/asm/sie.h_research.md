# Research: sources/linux/tools/arch/s390/include/uapi/asm/sie.h

## Purpose
This UAPI header defines s390 SIE intercept description tables and a simple intercepted-instruction decoder macro. It is designed for userspace and trace-event contexts that need table-like macro expansion rather than ordinary decoder functions.

## Important APIs/Data Structures
- `diagnose_codes`, `sigp_order_codes`, `icpt_prog_codes`, `icpt_insn_codes`, and `sie_intercept_code` are macro-expanded initializer lists mapping numeric codes to strings.
- `exit_code_ipa0()` and `exit_code()` build entries for intercepted instruction code tables.
- `INSN_DECODE_IPA0()` and `INSN_DECODE()` extract instruction keys from a 64-bit instruction image.
- `icpt_insn_decoder(insn)` chains conditional expressions to return a key usable with `icpt_insn_codes`.

## Control Flow
The decoder is deliberately a macro expression, not a switch or function. It tests the top instruction byte against known IPA0 values, extracts opcode bits from the appropriate position, and falls back to the top byte for generic entries.

## Dependencies
The header is self-contained. Consumers supply the table struct type expected by the initializer-list macros.

## Integration Points
KVM/s390 trace events, userspace tooling, and diagnostic decoders use the code tables and `icpt_insn_decoder()` to label SIE exits and intercepted instructions.

## Risks
The macro tables must stay synchronized with s390 architecture and KVM intercept behavior. Because tools may parse these macros, replacing them with functions or complex statements would break consumers. The decoder only handles listed formats and falls back for unrecognized ones.

## Test/Build Signals
Signals include successful trace-event compilation using the initializer macros and tests that intercepted instruction encodings map to expected mnemonics.
