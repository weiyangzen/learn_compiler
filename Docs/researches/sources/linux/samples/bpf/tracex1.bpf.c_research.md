# Research: sources/linux/samples/bpf/tracex1.bpf.c

## Purpose
- Introductory tracing BPF sample that attaches a multi-kprobe to network receive functions and prints selected packet/probe context data.

## Important APIs/Data Structures
- `SEC("kprobe.multi/__netif_receive_skb_core*")` attaches to matching kernel symbols.
- `bpf_prog1()` uses `struct pt_regs` context and trace-print helpers to emit diagnostic output.
- The GPL license section permits tracing helpers used by the sample.

## Control Flow
- Each matched kprobe invocation enters `bpf_prog1()`, reads the relevant argument from registers, emits trace output, and returns 0.
- No maps are used; trace pipe output is the only data channel.

## Dependencies
- Depends on kprobe.multi support and the target network receive symbol pattern existing in the running kernel.
- Requires tracefs to observe `bpf_trace_printk()` output.

## Integration Points
- Loaded by `tracex1_user.c`, which attaches the program and reads tracing output.
- Serves as a simple kprobe tracing example in the samples suite.

## Risks
- Kernel symbol names can change, causing auto-attach to fail or attach to a different set of functions.
- Trace-print output is slow and intended for demonstration only.

## Test/Build Signals
- Runtime signal is trace output after network receive activity.
- Build signal is BPF verifier acceptance of the kprobe program.
