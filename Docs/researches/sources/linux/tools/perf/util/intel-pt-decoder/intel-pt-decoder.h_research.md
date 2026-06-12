# Research: sources/linux/tools/perf/util/intel-pt-decoder/intel-pt-decoder.h

## Purpose
This header defines the public Intel PT decoder interface, decoder state reported to callers, packet-derived sample type flags, timing period modes, error codes, VMCS metadata, and block-item storage for event trace data.

## Important APIs/Data Structures
Important enums include `intel_pt_sample_type`, `intel_pt_period_type`, decoder error codes, `intel_pt_param_flags`, block types, and block type positions. `struct intel_pt_blk_items` stores masks and values for GP registers, PEBS records, LBR entries, XMM data, and 32-bit mode state. `struct intel_pt_vmcs_info` stores VMCS TSC offset reliability. `struct intel_pt_state` is the decoded output record containing sample type bits, IPs, timestamps, counters, flags, instruction data, block items, CFE/EVD metadata, and errors.

`struct intel_pt_buffer` represents trace input. `struct intel_pt_params` supplies callback hooks (`get_trace`, `walk_insn`, `pgd_ip`, `lookahead`, `findnew_vmcs_info`), timing parameters, decode flags, period configuration, and loop limits. Public functions include `intel_pt_decoder_new()`, `intel_pt_decoder_free()`, `intel_pt_decode()`, `intel_pt_fast_forward()`, `intel_pt_find_overlap()`, `intel_pt__strerror()`, and `intel_pt_set_first_timestamp()`.

## Control Flow
Callers populate `intel_pt_params`, create a decoder, repeatedly call `intel_pt_decode()` to receive `struct intel_pt_state`, optionally call `intel_pt_fast_forward()` to reposition by timestamp, and finally free the decoder. Snapshot/overlap users call `intel_pt_find_overlap()` before feeding buffers.

## Dependencies
The header depends on standard integer/size/bool types, Linux rbtree definitions for VMCS tracking, and `intel-pt-insn-decoder.h` for instruction metadata. Callback users must supply instruction walking and trace-buffer loading implementations.

## Integration Points
This is the contract between perf's auxtrace front end and the Intel PT byte/instruction decoders. It also exposes event trace block item layout to consumers that synthesize samples or report PEBS/LBR/register data.

## Risks
Many fields are protocol-coupled to Intel PT packet semantics, so enum or structure changes can break decoder consumers. Bit flags `INTEL_PT_IFLAG` and `INTEL_PT_ASYNC` share the same bit value by design, making context important. Block type mapping intentionally compresses sparse packet type numbers into dense array positions.

## Test/Build Signals
Compile coverage should include users with and without optional Intel PT features. Decoder tests should validate branch, instruction, transaction, PTWRITE, power, CBR, PSB, EVD, block-item, timing, VMCS, fast-forward, and overlap behaviors through the public API.
