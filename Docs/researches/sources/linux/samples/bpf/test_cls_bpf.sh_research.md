# Research: sources/linux/samples/bpf/test_cls_bpf.sh

## Purpose
- Minimal shell smoke test that exercises tc cls_bpf loading by attaching sample BPF programs to a dummy or selected interface.

## Important APIs/Data Structures
- Uses `ip` to create/configure a temporary interface when needed.
- Uses `tc qdisc` and `tc filter` commands to attach BPF classifier objects.
- Relies on shell variables such as `TC`/`IP` in the same style as other BPF sample tests.

## Control Flow
- The script prepares an interface, adds a clsact or ingress qdisc, installs BPF filters, and tears the setup down.
- Command failures cause the test to fail, while successful attachment and cleanup indicate tc cls_bpf is available.

## Dependencies
- Requires privileged networking operations, `iproute2` with BPF support, and prebuilt sample BPF objects.
- Depends on kernel tc classifier and BPF verifier support.

## Integration Points
- Serves as a samples-level tc BPF regression harness rather than a standalone application.
- Integrates with the sample BPF object build products in `samples/bpf`.

## Risks
- The script is environment-sensitive because qdisc and interface state can already exist.
- It validates attachability more than packet behavior, so successful completion does not prove data-plane semantics.

## Test/Build Signals
- Success is a zero exit status after tc filters are attached and removed.
- Failure is usually visible as an `ip` or `tc` command error.
