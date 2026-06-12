# Research: sources/linux/arch/xtensa/variants/test_mmuhifi_c3/include/variant/tie.h

## Purpose
This header declares the `test_mmuhifi_c3` variant's optional and TIE-register save-area layout in preprocessor form. It is the data model that lets generic Xtensa HAL consumers reason about coprocessor presence, register sets, and save-area sizes for this core.

## Important APIs/Data Structures
- Core coprocessor metadata: `XCHAL_CP_NUM`, `XCHAL_CP_MASK`, and the `XCHAL_CP1_*` macros for `AudioEngineLX`.
- Save-area sizing: `XCHAL_NCP_SA_SIZE` (`12`), `XCHAL_CP1_SA_SIZE` (`112`), and `XCHAL_TOTAL_SA_SIZE` (`128`).
- Expansion lists: `XCHAL_NCP_SA_LIST(s)` and `XCHAL_CP1_SA_LIST(s)`.
- `XCHAL_OP0_FORMAT_LENGTHS` exposes instruction-length encoding for this core's FLIX format mix.

## Control Flow
There is no executable logic; behavior is produced through macro expansion:
- Consumers define `XCHAL_SA_REG` and expand the save-area lists to generate tables or metadata.
- The NCP list covers `br`, `scompare1`, and `threadptr`.
- The CP1 list enumerates four user registers plus eight `aep*` and four `aeq*` regfile entries in an order that should match the assembler save macros.
- Empty list macros for CP0 and CP2-CP7 simplify generic code generation.

## Dependencies
- Intended to be paired with the variant's `tie-asm.h`.
- Requires external HAL code to understand the `XCHAL_SA_REG` callback signature and semantics.
- Encodes generated Xtensa-processor configuration rather than handwritten kernel policy.

## Integration Points
- Used by HAL save-area generators, debug metadata, and any code that needs exact register/save-size knowledge for `AudioEngineLX`.
- Must stay synchronized with assembler save/restore macros and with the broader core capabilities declared in `core.h`.
- The instruction-length table can be consumed by decode logic that needs per-opcode byte sizes.

## Risks
- A mismatch with `tie-asm.h` would produce save-area layout bugs that are difficult to diagnose.
- The register widths are nonuniform (`aep*` 48-bit, `aeq*` 56-bit, user regs narrower), so consumers that assume plain 32- or 64-bit packing may be wrong.
- This is variant-specific generated data; editing by hand risks desynchronizing toolchain-generated assumptions.

## Test/Build Signals
- The main build signal is successful expansion by HAL consumers that use `XCHAL_SA_REG`.
- Static validation is mostly cross-file consistency with the CP1 and NCP assembler save routines.
- Runtime issues would likely appear as broken coprocessor context save/restore rather than clean compile failures.
