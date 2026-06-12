# Research: sources/linux/include/uapi/linux/vm_sockets.h

## Purpose
Defines the AF_VSOCK socket address and socket option ABI for VM sockets.

## Important APIs/data structures
Exports socket option numbers for buffer sizing, peer host CID, trusted state, connect timeout, nonblocking TX/RX, CID and port constants, version macros, `struct sockaddr_vm`, `IOCTL_VM_SOCKETS_GET_LOCAL_CID`, `SOL_VSOCK`, and `VSOCK_RECVERR`.

## Control flow
User space creates an AF_VSOCK socket, binds or connects with `sockaddr_vm`, optionally configures buffer and timeout options, and can query the local CID through ioctl.

## Dependencies
Includes either `sys/socket.h` for non-kernel consumers or Linux socket/types headers for kernel/UAPI builds.

## Integration points
Consumed by libc-facing applications, guest agents, host services, virtio/vmci/hyperv vsock transports, and diagnostics.

## Risks
Compatibility around `SO_VM_SOCKETS_CONNECT_TIMEOUT` differs by word size and time ABI. CID constants have special routing semantics that user space must not reinterpret casually.

## Test/build signals
Signals include compiling user-space consumers, bind/connect/listen/accept tests, buffer option tests, local CID ioctl, and timeout behavior on 32-bit and 64-bit builds.
