# Research: sources/linux/tools/testing/selftests/kvm/hardware_disable_test.c

## Purpose
This stress test attempts to reproduce crashes around `kvm_arch_hardware_disable()` and user return notifier unregistering by repeatedly forking VMs with busy vCPU threads, many unrelated userspace threads, and abrupt process termination.

## Important APIs/Data Structures
- Constants `VCPU_NUM`, `SLEEPING_THREAD_NUM`, `FORK_NUM`, and `DELAY_US_MAX` set stress dimensions.
- A named semaphore `sem` coordinates parent and child after vCPU/sleeper threads have launched.
- `guest_code()` is an infinite guest loop; `run_vcpu()` expects never to return normally.

## Control Flow
`main()` creates a named semaphore and loops `FORK_NUM` times. Each child calls `run_test()`, creates a VM with four vCPUs, starts a thread running each vCPU, starts multiple extra threads repeatedly opening `/dev/null`, pins threads to CPUs 0 through 3, posts the semaphore, and then joins vCPU threads that should never exit. The parent waits until child setup is complete, sleeps a random short delay, verifies the child did not exit prematurely, and kills it with `SIGKILL`.

## Dependencies
The file depends on pthreads, semaphores, fork/wait/kill, CPU affinity APIs, and KVM selftest VM/vCPU helpers. It uses `/dev/null` activity to create host threads returning to userspace.

## Integration Points
The KVM integration is intentionally simple: repeated `vm_create()`, `vm_vcpu_add()`, and `vcpu_run()` calls under fork/kill churn. The target behavior is KVM hardware enable/disable cleanup during process teardown.

## Risks
The test assumes at least CPUs 0-3 are valid affinity targets. It is intentionally destructive to child processes and can be noisy/heavy because it forks 512 times and creates many threads per child. Normal vCPU exits are failures.

## Test/Build Signals
Success is completion of all fork/kill iterations without premature child exit or parent assertion. Any child nonzero exit is propagated by `wait_for_child_setup()` so skips/failures are visible.
