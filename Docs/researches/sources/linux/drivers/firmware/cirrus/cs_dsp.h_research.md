# Research: sources/linux/drivers/firmware/cirrus/cs_dsp.h

## Purpose
This private header supplies the local include guard for the firmware Cirrus DSP implementation and conditionally declares a KUnit-only helper used by tests.

## Important APIs/Data Structures
- Include guard: `FW_CS_DSP_H`.
- Conditional API: `bool cs_dsp_can_emit_message(void);` when `CONFIG_KUNIT` is enabled.
No data structures are declared in this file.

## Control Flow
There is no runtime control flow. The preprocessor exposes `cs_dsp_can_emit_message()` only for KUnit builds. Non-KUnit builds see only the include guard.

## Dependencies
The only visible dependency is `CONFIG_KUNIT`. The header assumes the definition of `bool` is available through normal kernel include ordering in users of the header.

## Integration Points
`cs_dsp.c` includes this header and exports `cs_dsp_can_emit_message()` under KUnit. KUnit test utility and test files can include it to access that test-only symbol while keeping the production API surface smaller.

## Risks
Because the declaration is KUnit-only, any non-test code attempting to call `cs_dsp_can_emit_message()` will fail to compile when `CONFIG_KUNIT` is disabled. The header is intentionally private; expanding it into a broader API would need namespace and documentation review.

## Test/Build Signals
KUnit-enabled builds should see a matching declaration and definition for `cs_dsp_can_emit_message()`. Non-KUnit builds should compile without exposing the symbol declaration from this header.
