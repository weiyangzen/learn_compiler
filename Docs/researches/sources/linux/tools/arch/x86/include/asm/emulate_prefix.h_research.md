# Research: sources/linux/tools/arch/x86/include/asm/emulate_prefix.h

## Purpose
`emulate_prefix.h` defines the special byte sequences used by Xen and KVM to mark instructions that should be handled by hypervisor instruction emulation.

## Important APIs/Data Structures
- `__XEN_EMULATE_PREFIX` expands to `ud2` followed by the ASCII bytes for `xen`.
- `__KVM_EMULATE_PREFIX` expands to `ud2` followed by the ASCII bytes for `kvm`.
- The values are raw byte lists intended for array initializers or inline assembly emission.

## Control Flow
The header has no control flow. The instruction decoder in `lib/insn.c` builds static byte arrays from these macros, probes the current instruction stream for either prefix, records `emulate_prefix_size`, and advances decoding past the matched marker.

## Dependencies
- Depends only on preprocessor include guards.
- Semantically tied to x86 `UD2` encoding and hypervisor instruction-emulation conventions.
- Consumed by `sources/linux/tools/arch/x86/lib/insn.c`.

## Integration Points
- `insn_has_emulate_prefix()` in `insn.h` exposes whether one of these prefixes was seen.
- Decoding integration lets tools understand kernel instruction streams containing Xen or KVM emulation markers before the real opcode.
- The byte sequences must match the corresponding kernel/hypervisor ABI conventions.

## Risks
- Changing bytes would break decoding of existing paravirtualized instruction streams.
- The comment notes that the KVM sequence does not decode as a whole instruction, so careless consumers can desynchronize instruction boundaries.
- Buffer-length handling is critical because `lib/insn.c` peeks each prefix byte.

## Test/Build Signals
- Build signal is successful inclusion from `lib/insn.c`.
- Decoder tests should include buffers beginning with the Xen and KVM byte sequences and verify `emulate_prefix_size`.
- Negative tests should verify truncated prefixes return decode errors instead of reading past the buffer.
