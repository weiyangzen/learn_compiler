# Research: sources/linux/tools/perf/util/intel-pt-decoder/intel-pt-decoder.c

## Purpose
`intel-pt-decoder.c` implements the Intel Processor Trace decoder state machine. It consumes Intel PT packets, reconstructs control flow with caller-provided instruction walking, maintains timing and cycle estimates, handles synchronization/resynchronization, supports VM time correlation, trims overlapping snapshot buffers, and exposes decoded events as `struct intel_pt_state`.

## Important APIs/Data Structures
`struct intel_pt_decoder` is the central state object. It stores caller callbacks, current packet and buffer positions, IP history, TNT/TIP/FUP state, transaction and paging flags, timestamps, CTC/MTC/CYC conversion state, period sampling counters, return stack compression data, block packet state, EVD storage, VMCS/time-correlation state, and loop detection counters.

Internal data structures include `struct intel_pt_blk` / `struct intel_pt_stack` for compressed return tracking and `struct fast_forward_data` for timestamp repositioning. Public entry points are `intel_pt_decoder_new()`, `intel_pt_decoder_free()`, `intel_pt_decode()`, `intel_pt_fast_forward()`, `intel_pt_find_overlap()`, `intel_pt__strerror()`, and `intel_pt_set_first_timestamp()`.

## Control Flow
Decoder creation copies parameters, configures period sampling, timing ratios, CYC thresholds, loop limits, and initial packet state. `intel_pt_decode()` loops over the current packet state: sync to PSB, sync to IP, walk normal trace, consume TNT, TIP, FUP, PSB FUP, resample, or perform VM time correlation. It maps internal negative errno values to Intel PT error codes and updates timestamps, non-root flags, cycle counters, CBR-change notifications, and output state fields.

Packet input flows through `intel_pt_get_data()`, split-packet handling, and `intel_pt_get_next_packet()`. Control-flow reconstruction uses `walk_insn` to advance instructions and compare packet targets. Timing flows from TSC, MTC, TMA, CYC, CBR, and buffer reference timestamps. Snapshot support scans PSB/TSC packets to find non-overlapped data and can fast-forward to a PSB before a target timestamp.

## Dependencies
The file depends on the Intel PT packet decoder, instruction decoder types, logging helpers, perf auxtrace alignment, Linux string/compiler/zalloc helpers, and caller-provided callbacks for trace buffers, instruction walking, paging decisions, lookahead, and VMCS metadata.

## Integration Points
The decoder is consumed by perf Intel PT auxtrace processing. Its output state drives synthesized branch/instruction/transaction/power/PTWRITE/CBR/block samples. Its overlap and fast-forward helpers are used by snapshot and time-range processing before normal decode.

## Risks
The state machine has many recovery paths; incorrect state transitions can duplicate samples, lose synchronization, or misattribute IPs. Timing is approximate when packets slip or CYC/TSC/MTC ratios are incomplete. VM time correlation depends on reliable VMCS metadata. Loop detection and stuck-IP handling must prevent infinite decoding without rejecting valid tight loops. Split packets and out-of-order TSCs are especially fragile.

## Test/Build Signals
Signals include successful perf Intel PT decode builds, packet-level tests for PSB/TSC/TNT/TIP/FUP/CYC/MTC/TMA handling, trace/instruction mismatch tests, snapshot overlap tests with and without TSC, fast-forward by timestamp, VM time-correlation cases, lost/overflow/error paths, and period sampling correctness for instruction, tick, and MTC modes.
