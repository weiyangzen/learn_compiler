# Research: sources/linux/arch/x86/include/uapi/asm/msr.h

## Purpose
Declares the userspace ioctl ABI for reading and writing x86 model-specific registers via the MSR driver.

## Important APIs/Data Structures
The interface consists of `X86_IOC_RDMSR_REGS` and `X86_IOC_WRMSR_REGS` using an 8-element `__u32` register array payload.

## Control Flow
Userspace issues the read/write ioctls to the MSR device; the kernel interprets the array as the register selection and value transfer buffer.

## Dependencies
Includes `linux/types.h` and `linux/ioctl.h`.

## Integration Points
Bridges privileged userspace tools and the x86 MSR driver for low-level CPU configuration and diagnostics.

## Risks
MSR access is inherently sensitive. ABI mistakes or misuse can crash the system or misconfigure CPU state, so the ioctl contract must remain exact.

## Test/Build Signals
Build signal is header availability when `CONFIG_X86_MSR` code is built. Runtime signal is correct MSR read/write behavior through the device interface.
