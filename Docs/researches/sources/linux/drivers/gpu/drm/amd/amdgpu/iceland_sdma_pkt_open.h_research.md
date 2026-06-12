# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/iceland_sdma_pkt_open.h

## Purpose

This header describes the public packet layout for the Iceland SDMA command processor. It is a generated-style collection of opcode constants, sub-opcode constants, packet word offsets, masks, shifts, and packing macros used by command emission code to build SDMA ring packets.

## Important APIs/data structures

The file exports only preprocessor symbols. Top-level operation selectors include `SDMA_OP_NOP`, `SDMA_OP_COPY`, `SDMA_OP_WRITE`, `SDMA_OP_INDIRECT`, `SDMA_OP_FENCE`, `SDMA_OP_TRAP`, `SDMA_OP_SEM`, `SDMA_OP_POLL_REGMEM`, `SDMA_OP_COND_EXE`, `SDMA_OP_ATOMIC`, `SDMA_OP_CONST_FILL`, `SDMA_OP_GEN_PTEPDE`, `SDMA_OP_TIMESTAMP`, `SDMA_OP_SRBM_WRITE`, and `SDMA_OP_PRE_EXE`.

Each packet family has field triples such as `<field>_offset`, `<field>_mask`, `<field>_shift`, plus a packing macro like `SDMA_PKT_COPY_LINEAR_COUNT_COUNT(x)`. The major packet families covered are linear, broadcast-linear, linear sub-window, tiled, tiled sub-window, tiled-to-tiled sub-window, SOA copy, linear/tiled writes, indirect execution, semaphore, fence, SRBM write, pre-execution, conditional execution, constant fill, poll register/memory, timestamp set/get/global get, trap, and NOP.

## Control flow

There is no runtime control flow. Consumers compose DWORD packet streams by OR-ing the provided field macros into command words at the documented offsets. The implicit flow is: select `op` and `sub_op`, populate packet-specific address/count/parameter words, then submit the DWORD sequence to an SDMA ring.

## Dependencies

The header is self-contained aside from the include guard. It depends on C preprocessor arithmetic and on consumers knowing the SDMA packet word order. The constants encode ASIC-specific hardware ABI rather than Linux data types.

## Integration points

This file integrates with AMDGPU SDMA command emitters that target Iceland-era SDMA packet formats. It also acts as a contract between software ring construction and SDMA firmware/hardware parsing. Packet encoders can use the `_offset` values to place words and the `_MASK/_SHIFT` macros to pack fields.

## Risks

The macros mask before shifting, so a caller that passes an out-of-range value silently truncates it. Address fields are split into low/high DWORDs; mistakes in alignment-sensitive fields such as timestamp write addresses or tiled layout fields can produce hard-to-debug GPU faults. Because the header is generated-style and very broad, manual edits risk introducing one-bit ABI regressions across command submission paths.

## Test/build signals

Build coverage comes from C compilation of SDMA users that include this header. Useful validation is packet-level testing on affected ASICs: copy/fill/fence/semaphore/timestamp/poll/trap operations should complete, ring fences should advance, and invalid packet construction should not be observed in GPU fault logs. Static checks can confirm the header compiles standalone and that command emitters do not pass values wider than the documented masks.
