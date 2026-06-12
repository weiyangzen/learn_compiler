# Research: sources/linux/security/selinux/include/ima.h

## Purpose
`ima.h` exposes SELinux-to-IMA measurement hooks while compiling to no-ops when IMA is disabled. It is the public header for measuring SELinux state and policy.

## Important APIs/Data Structures
The APIs are `selinux_ima_measure_state()` and `selinux_ima_measure_state_locked()`. There are no local data structures in this header; state is defined through `security.h`.

## Control Flow
With `CONFIG_IMA`, callers link to the implementations in `ima.c`. Without `CONFIG_IMA`, both inline functions return immediately, allowing SELinux code to call measurement hooks unconditionally.

## Dependencies
The header includes local `security.h` and depends on `CONFIG_IMA` to select declarations versus stubs.

## Integration Points
SELinux policy and state-change code can include this header to trigger IMA measurements without scattering preprocessor conditionals. The locked variant is for paths already holding `selinux_state.policy_mutex`.

## Risks
Calling the wrong variant can create lockdep failures or deadlocks in the implementation. No-op stubs mean tests must include an IMA-enabled configuration to verify measurement behavior.

## Test/Build Signals
Build signals include clean compilation with `CONFIG_IMA=y` and `CONFIG_IMA=n`. Runtime signals include IMA measurement list entries only in the enabled configuration and lockdep cleanliness for locked/unlocked call sites.
