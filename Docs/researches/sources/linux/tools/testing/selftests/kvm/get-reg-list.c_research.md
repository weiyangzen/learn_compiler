# Research: sources/linux/tools/testing/selftests/kvm/get-reg-list.c

## Purpose
This regression test compares KVM's current `KVM_GET_REG_LIST` output against architecture-supplied blessed register lists. It allows new registers but fails if blessed registers are missing or if present blessed registers cannot be read, written back, or rejected as expected.

## Important APIs/Data Structures
- External `vcpu_configs[]` and `vcpu_configs_n` provide architecture-specific register-list configurations and sublists.
- `reg_list` holds the runtime `struct kvm_reg_list`; `blessed_reg` is the flattened blessed list.
- Weak hooks (`filter_reg`, `print_reg`, `check_supported_reg`, `check_reject_set`, `finalize_vcpu`) allow architecture-specific behavior.
- On arm64, `prepare_vcpu_init()` builds `struct kvm_vcpu_init` from sublist features and capabilities.

## Control Flow
`main()` parses `--config`, `--list`, and `--list-filtered`. It forks once per selected configuration so failures or skips are isolated. `run_test()` checks required capabilities, creates a barebones VM and configured vCPU, finalizes it, obtains the register list, optionally prints lists, then flattens blessed sublists. For every present blessed register, it reads the register and either writes the same value back, skips set, or verifies set rejection. It counts new and missing registers and fails on missing registers or get/set/reject errors.

## Dependencies
The file depends on architecture-provided `struct vcpu_reg_list` data and macros such as `for_each_sublist()`, KVM one-reg helpers, process control (`fork`, `wait`), and selftest assertion utilities.

## Integration Points
It integrates directly with `KVM_GET_REG_LIST`, `KVM_GET_ONE_REG`, and `KVM_SET_ONE_REG`. On arm64 it also integrates with `KVM_ARM_PREFERRED_TARGET` and `aarch64_vcpu_setup()` for feature-specific vCPU configurations.

## Risks
The blessed list must be maintained conservatively: new registers are informational, but missing blessed registers are treated as regressions. Some registers intentionally reject or skip set, so architecture sublists must classify them accurately. The help path contains an `av[1]` reference in the `--help` condition, so argument handling depends on normal invocation with at least one option.

## Test/Build Signals
Pass output is `<config>: PASS`. `--list` can regenerate candidate blessed entries. The program returns failure if any child exits with a non-skip nonzero status.
