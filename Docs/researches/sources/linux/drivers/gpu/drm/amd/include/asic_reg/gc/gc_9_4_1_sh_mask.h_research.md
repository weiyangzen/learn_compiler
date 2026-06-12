# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_1_sh_mask.h

## Purpose

This header is the GC 9.4.1 register field-definition companion to the offset map. It provides preprocessor constants for bit shifts and bit masks so AMDGPU code can construct and decode fields in 32-bit graphics-core registers without hard-coded bit positions.

The file is declarative generated-style data. It has an AMD permissive license block, an include guard, address-block/register comments, and `#define` constants. It has no executable C code and no runtime state.

## Important APIs/Data Structures

The public interface is the macro set named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

- Include guard: `_gc_9_4_1_SH_MASK_HEADER`.
- Command processor and dispatch EDC fields cover CPF, CPG, CPC, and DC counters, typically split into SEC and DED counts for tags, ROQs, DMA, scratch, ucode, state, invocation, and restore paths.
- GDS fields cover GDS memory, GRBM-facing counts, ordered-append DED bits, and OA physical/pipe memory SEC/DED counters.
- Shader and texture fields cover SPI, SQC, SQ, TA, TD, TCP, TCI, TCC, and TCA EDC counters. Many counters use repeated two-bit fields for SEC/DED values across FIFOs, RAMs, banks, pipes, compute units, LDS, SGPR, VGPR, and cache structures.
- GCEA fields cover multiple EDC counter registers plus `GCEA_ERR_STATUS` response/status, data parity, clear, busy-on-error, and FUE flag bits.
- `GRBM_GFX_INDEX` fields define instance, shader-array, and shader-engine selection plus broadcast-write control bits.
- ATC L2, VML2, walker, and UTCL2 fields define ECC/DSM index fields and SEC/DED count fields in cache and memory ECC control registers.
- RLC fields cover RLCG/RLCV instruction and scratch RAM, TCTAG, SPM, SRM, and per-shader-engine SPM scratch RAM SEC/DED counters.

The file contains hundreds of constants: every meaningful field is represented by a shift constant and a mask constant, with a few reserved or unused masks also described.

## Control Flow

There is no runtime control flow. The only compile-time control is the include guard.

Operational control flow lives in consumers. Typical code reads a register from the matching offset header, masks out a field with `<REGISTER>__<FIELD>_MASK`, shifts it by `<REGISTER>__<FIELD>__SHIFT`, and interprets the resulting counter or status value. For writes, consumers shift a field value into position, mask it, and merge it into the register value according to the register's side-effect rules.

## Dependencies

This file has no `#include` directives and does not depend on C types or kernel helpers directly. Its practical dependencies are:

- The matching GC 9.4.1 offset header, which supplies the `mm...` register names and base indices for the registers whose fields are described here.
- AMDGPU register-access and bitfield helper conventions used by consumers to apply masks and shifts safely.
- The GC 9.4.1 hardware register database that defines the authoritative field positions, widths, and names.

The names are intended to line up with the offset header's register names after dropping the `mm` prefix. If a consumer mixes this header with a different GC generation's offset header, field positions may silently be wrong.

## Integration Points

This header integrates with AMDGPU graphics-core initialization, diagnostics, and reliability code that needs to inspect or program GC register fields:

- EDC/ECC reporting paths can decode SEC and DED counter fields across CP, GDS, SPI, SQC/SQ, TA/TD, TCP/TCC, GCEA, UTCL2/VML2, and RLC blocks.
- GRBM indexed-register access uses `GRBM_GFX_INDEX` masks to select instance, shader-array, and shader-engine targets or broadcast writes.
- GCEA error handling can inspect and clear response-status and parity/status bits through `GCEA_ERR_STATUS` fields.
- UTCL2/VML2 ECC and ATC L2 DSM flows use index and control-field masks when selecting entries and reading cache/memory ECC counts.
- RAS-style health monitoring and hardware debug tools can aggregate the two-bit and eight-bit counter fields into higher-level error reports.

## Risks

- A wrong shift or mask can produce plausible-looking but incorrect counter values or can update the wrong hardware bit during register writes.
- Many SEC/DED counter fields are only two bits wide. Consumers must handle saturation, wrap, or read/clear behavior according to hardware rules outside this header.
- Several masks use high bits, including values such as `0x80000000L` and `0xC0000000L`; consumers should avoid signedness assumptions when combining these constants.
- The file includes unused/reserved field masks for some registers. Code should not treat these as writable functional fields unless the hardware contract explicitly says so.
- Repetitive field families across banks, pipes, compute units, shader engines, and memory paths are easy to misuse by choosing the wrong similarly named field.
- Like the offset header, this file is generated hardware-contract data; manual edits risk divergence from the source register database.

## Test/Build Signals

Useful validation is indirect:

- AMDGPU objects that include GC 9.4.1 register headers compile with all referenced shift and mask macro names resolved.
- Static checks can confirm each active field has a matching `__SHIFT` and `_MASK`, and that field masks are consistent with their shift and intended width.
- Runtime GC diagnostics on GC 9.4.1 hardware decode EDC/ECC counters into plausible SEC/DED values for CP, shader, texture/cache, GCEA, UTCL2/VML2, and RLC blocks.
- GRBM instance-selection tests or debug paths can verify that `GRBM_GFX_INDEX` targeting and broadcast bits affect the intended shader engine, shader array, or instance.
- Error-injection or RAS validation, where available, should show expected counter/status field changes and successful clearing behavior through the consumer code that uses these masks.
