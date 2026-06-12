# Research: sources/linux/drivers/hid/bpf/Kconfig

## Purpose
This Kconfig file exposes HID-BPF support, allowing eBPF programs to attach to HID devices for report descriptor fixes, event rewriting, and device I/O helpers.

## Important APIs/Data Structures
- `menu "HID-BPF support"` groups the option under the HID menu.
- `config HID_BPF` is a boolean option named "HID-BPF support".
- It depends on `BPF_JIT`, `BPF_SYSCALL`, and `DYNAMIC_FTRACE_WITH_DIRECT_CALLS`.
- The help text points to `Documentation/hid/hid-bpf.rst`.

## Control Flow
There is no runtime flow. Selecting `HID_BPF` enables the HID-BPF build in `drivers/hid/Makefile` and `drivers/hid/bpf/Makefile`.

## Dependencies
HID-BPF requires BPF syscall infrastructure, a JIT, and dynamic ftrace direct calls. These dependencies reflect its use of BPF struct_ops, kfuncs, and runtime dispatch hooks.

## Integration Points
The parent HID Kconfig sources this file after the special HID driver menu. `CONFIG_HID_BPF` controls building the `bpf/` subdirectory and the `hid_bpf.o` aggregate.

## Risks
Because the option is boolean rather than tristate, it is built into kernels that select it. Dependency drift can make HID-BPF visible without the verifier or tracing features required by the implementation.

## Test/Build Signals
Build coverage should include `CONFIG_HID_BPF=y` with required BPF/ftrace features enabled. Runtime signals include successful late init registration of HID-BPF kfunc sets and `hid_bpf_ops` struct_ops.
