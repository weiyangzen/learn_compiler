# Research: sources/linux/tools/perf/arch/x86/tests/intel-pt-test.c

## Purpose

`intel-pt-test.c` contains x86 perf self-tests for Intel Processor Trace support. One part feeds fixed byte sequences into the Intel PT packet decoder and checks decoded packet type, count, payload, length, and context transitions. The second part checks that Intel PT CPUID capabilities remain compatible across hybrid CPUs.

## Important APIs and Data Structures

The packet decoder test uses a file-local `struct test_data` with input length, packet bytes, starting `enum intel_pt_pkt_ctx`, expected `struct intel_pt_pkt`, expected new context, and a `ctx_unchanged` flag.

Important functions are:

- `dump_packet()` prints bytes and packet descriptions through `intel_pt_pkt_desc()`.
- `test_one()` calls `intel_pt_get_packet()` and validates one test vector.
- `test_ctx_unchanged()` verifies that packets marked context-independent leave all tested contexts unchanged after `intel_pt_upd_pkt_ctx()`.
- `test__intel_pt_pkt_decoder()` is the packet decoder test entry point.
- `get_pt_caps()` reads Intel PT CPUID leaf 20 subleafs for a CPU.
- `compare_caps()` checks masked capability compatibility against CPU 0.
- `test__intel_pt_hybrid_compat()` is the hybrid compatibility test entry point.

The CPUID side uses `struct cpuid_result` and `struct pt_caps` to store two subleafs with EAX/EBX/ECX/EDX fields.

## Control Flow

For packet decoding, `test__intel_pt_pkt_decoder()` iterates the `data[]` table until `len == 0`. Each entry is decoded, optionally checked for context stability under no-context, 4-byte block, and 8-byte block contexts, then compared field-by-field.

For hybrid compatibility, `test__intel_pt_hybrid_compat()` first checks CPUID leaf 7 bit 15 via `is_hybrid()`. Non-hybrid machines are skipped. On hybrid systems it captures CPU 0 Intel PT capabilities, walks CPUs from 1 to `cpu__max_cpu().cpu`, skips inaccessible CPUs, ignores CPUs with capabilities identical to the previous CPU, and compares differing capability sets against CPU 0 using masks and an address-filter count rule.

## Dependencies

The file depends on Intel PT packet decoder APIs, perf test infrastructure, `../util/cpuid.h`, CPU map helpers, Linux bit macros, string helpers, and `sched_setaffinity()`. CPUID probing depends on being able to set process affinity to the target CPU before executing `cpuid`.

## Integration Points

`test__intel_pt_pkt_decoder()` integrates with the Intel PT packet decoder by testing many packet families, including PAD, TNT, TIP, PGE/PGD, FUP, PIP, MODE, TSC/MTC/TMA, CYC, VMCS, PSB, PTWRITE, EXSTOP, power packets, block packets, CFE, and EVD.

`test__intel_pt_hybrid_compat()` integrates with platform capability discovery. It verifies that perf can rely on Intel PT feature compatibility across hybrid CPUs, while allowing some CPUs to expose a superset of masked capabilities or at least as many address filters as CPU 0.

## Risks

Packet tests are brittle by design: any intentional packet-decoder semantic change requires updating exact expected type/count/payload/context fields. Context handling is subtle because some packets must mutate context while timing-like packets must leave it unchanged.

The hybrid test can be affected by CPU hotplug, affinity restrictions, containers, or unusual topology. It also assumes CPU 0 is a valid baseline and that the selected CPUID masks capture the compatibility contract correctly.

## Test/Build Signals

Build success confirms Intel PT decoder and CPUID helper declarations match. Runtime signals are `TEST_OK`, `TEST_FAIL`, or `TEST_SKIP` for non-hybrid systems. Verbose output prints failing bytes, decoded packet descriptions, expected versus actual fields, CPUID leaf values, and per-CPU compatibility results.
