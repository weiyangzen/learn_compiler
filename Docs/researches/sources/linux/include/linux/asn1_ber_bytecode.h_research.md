# Research: sources/linux/include/linux/asn1_ber_bytecode.h

## Purpose
This header defines the internal bytecode model used by the kernel ASN.1 BER parser state machine.

## Important APIs and Data Structures
`asn1_action_t` is the callback signature invoked with parser context, header length, tag, value pointer, and value length. `struct asn1_decoder` contains the bytecode machine, machine length, and action table. `enum asn1_opcode` defines match, skip, action, jump, conditional, complete, sequence/set end, and return opcodes with bit masks describing opcode subfeatures. Helper macros `_tag()`, `_tagn()`, `_jump_target()`, and `_action()` encode bytecode operands.

## Control Flow
Generated ASN.1 bytecode drives the decoder by matching incoming tags, optionally skipping optional fields, invoking actions, jumping to nested productions, and ending sequences/sets or returning from them. The header encodes that control language but does not execute it.

## Dependencies
It includes `linux/asn1.h` and, under `__KERNEL__`, `linux/types.h`. The decoder implementation in `asn1_decoder.h` consumes `struct asn1_decoder` bytecode.

## Integration Points
ASN.1 compiler-generated parsers, key parsers, certificate parsers, and any BER/DER kernel decoder tables integrate through this bytecode representation and action callback table.

## Risks
Opcode values are an internal ABI between the ASN.1 compiler/generator and runtime decoder; mismatches can misparse security-sensitive data. Optional and conditional opcodes can skip expected validation if generated incorrectly. Action callbacks receive raw value pointers and lengths and must validate content.

## Test and Build Signals
Build signals include generated ASN.1 bytecode tables compiling against these definitions. Runtime signals include decoder acceptance of valid BER/DER payloads, rejection of malformed tag/length structures, and action callbacks receiving expected fields.
