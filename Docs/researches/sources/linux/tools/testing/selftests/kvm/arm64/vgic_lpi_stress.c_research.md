# Research: sources/linux/tools/testing/selftests/kvm/arm64/vgic_lpi_stress.c

## Purpose
This selftest stress-tests KVM's GICv3 ITS emulation by creating many LPI mappings and concurrently signaling MSIs while vCPU threads handle guest LPIs.

## Important APIs/Data Structures
- `struct test_data` holds guest-visible configuration: stop flag, CPU/device/event counts, ITS table GPAs, command queue VA/GPA, ITT base, and LPI property/pending tables.
- `GIC_LPI_OFFSET` is the first LPI INTID used for mappings.
- `TEST_MEMSLOT_INDEX` identifies the extra memslot backing ITS, LPI, and pending tables.
- Worker threads use `pthread_barrier_t test_setup_barrier` to align vCPU readiness and MSI signaling start.

## Control Flow
`main()` requires VGICv3, parses `-v`, `-d`, `-e`, and `-i`, warns if requested threads exceed online processors, then creates the VM. Host setup allocates a top-of-IPA memslot, creates the ITS device, allocates guest tables, initializes LPI properties, and syncs `test_data` into the guest. Guest vCPUs initialize GICv3, enable LPIs per redistributor, and CPU0 initializes ITS tables and commands. Host LPI worker threads repeatedly call `KVM_SIGNAL_MSI`; vCPU threads run until host sets `request_vcpus_stop`. The test reports LPI signaling rate.

## Dependencies
The file depends on KVM VM memory allocation helpers, GICv3/ITS constants and command helpers, `vgic_its_setup()`, pthreads, atomics, and `sysinfo` processor-count reporting.

## Integration Points
It integrates with KVM ITS through `vgic_its_setup()` and `KVM_SIGNAL_MSI`. Guest-side integration uses `gic_init()`, `gic_rdist_enable_lpis()`, and ITS command construction helpers (`its_send_mapd_cmd()`, `its_send_mapc_cmd()`, `its_send_mapti_cmd()`, `its_send_invall_cmd()`, `its_send_sync_cmd()`).

## Risks
The test is concurrency-heavy; incorrect barriers or guest stop propagation can hang vCPU threads. Table sizing assumes 64K chunks per device/table and enough high IPA space. `KVM_SIGNAL_MSI` must return 1; any missing translation is treated as failure. Performance output can degrade significantly if thread count exceeds CPU count.

## Test/Build Signals
Unsupported VGICv3 skips. Failures are `TEST_ASSERT`/guest assertion failures. The main positive runtime signal is completion plus the printed `Rate: ... LPIs/sec`.
