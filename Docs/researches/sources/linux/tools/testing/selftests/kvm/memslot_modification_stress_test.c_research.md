# Research: sources/linux/tools/testing/selftests/kvm/memslot_modification_stress_test.c

## Purpose
Stress-tests KVM behavior while vCPUs continuously access memory and the host repeatedly adds and removes a dummy memslot near the memstress region.

## Important APIs/Data Structures
- `vcpu_worker()` runs each memstress vCPU until `memstress_args.stop_vcpus` and accepts only `UCALL_SYNC`.
- `add_remove_memslot()` repeatedly creates and deletes `DUMMY_MEMSLOT_INDEX`.
- `struct test_params` carries delay, iteration count, memory partitioning mode, and x86 slot-zap quirk option.
- `run_test()` creates the memstress VM, starts vCPU threads, performs memslot modifications, joins threads, and destroys the VM.
- `main()` parses guest mode, delay, memory size, vCPU count, overlap mode, iterations, and optional x86 quirk disabling.

## Control Flow
For each selected guest mode, the test creates a memstress VM with one backing region per requested configuration. vCPU worker threads continuously run guest memory accesses and handle sync ucalls. The host calculates a dummy GPA immediately below the memstress region and loops through add/delete operations with optional sleeps. After modifications, memstress join logic stops vCPUs and the VM is destroyed.

## Dependencies
Includes memstress, processor, test utility, guest mode, and ucall headers. Uses KVM capability checks for max vCPUs and optionally `KVM_CAP_DISABLE_QUIRKS2`/`KVM_X86_QUIRK_SLOT_ZAP_ALL` on x86.

## Integration Points
Builds directly on generic memstress VM creation/thread helpers and KVM memory region management. It is a focused consumer of ucall sync handling under memslot churn.

## Risks
Timing and race coverage depend on delay, iteration count, host load, and vCPU count. The dummy memslot placement assumes the memstress region is at the top of the guest physical address space. x86 quirk behavior changes semantics and requires host capability support.

## Test/Build Signals
Pass signal is completion across all selected guest modes without invalid exits or assertions. Command-line `-q` is skipped unless the required x86 quirk-disable capability is available.
