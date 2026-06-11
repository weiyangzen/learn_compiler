# Research: sources/llvm-project/llvm/lib/ProfileData/ETMTraceDecoder.cpp

Source group: `group-006375-ec2d7184ddd6`
Grouped report: `Docs/researches/groups/group-006375-ec2d7184ddd6_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/ETMTraceDecoder.cpp`
Purpose: wraps OpenCSD to decode Arm ETM instruction trace into executed instruction ranges reported through an `ETMDecoder::Callback`.

- Important symbols: `ETMTraceConfig` derives an OpenCSD ETMv4 configuration from the target `Triple` and CoreSight trace ID; `ETMDecoderImpl::initialize` builds/configures the decoder tree; the static `processTrace` callback translates `OCSD_GEN_TRC_ELEM_INSTR_RANGE` elements into inclusive address ranges.
- Binary mapping: `mapELFSegments` scans ELF program headers and registers executable `PT_LOAD` regions with OpenCSD so trace addresses can be resolved against the input binary.
- Decode loop: `ETMDecoderImpl::processTrace` resets the decoder, feeds trace bytes incrementally, flushes on `OCSD_RESP_WAIT`, resynchronizes by skipping a byte on stalls, and ends with `OCSD_OP_EOT`.
- Dependencies/integration: requires `HAVE_OPENCSD`; depends on LLVM object-file support and ARM target parsing; likely feeds profile-generation tooling via the callback interface rather than coverage mapping.
- Risks/study notes: support is explicitly limited to Arm M-profile ETM targets with parsed arch version 7/8; only ELF executable segments are mapped; stall recovery intentionally drops bytes to regain sync; fatal decoder errors are collapsed into generic strings, so diagnosing trace corruption may require OpenCSD-level debugging.
- Fallback behavior: without OpenCSD, `ETMDecoder::create` always returns `"OpenCSD not enabled."`
