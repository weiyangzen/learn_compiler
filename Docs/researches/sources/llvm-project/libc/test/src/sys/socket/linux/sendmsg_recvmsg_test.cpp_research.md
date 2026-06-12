# Research: sources/llvm-project/libc/test/src/sys/socket/linux/sendmsg_recvmsg_test.cpp

## Purpose
Documents the LLVM libc unit test for `sendmsg, recvmsg, socketpair, getsockopt, close, fcntl, memcpy, memset`. The file verifies Linux/POSIX syscall wrapper behavior, errno propagation, and resource lifecycle handling through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `sendmsg, recvmsg, socketpair, getsockopt, close, fcntl, memcpy, memset`.
- Test cases: `LlvmLibcSendMsgRecvMsgTest.SucceedsWithSocketPair`, `LlvmLibcSendMsgRecvMsgTest.CmsgDetails`, `LlvmLibcSendMsgRecvMsgTest.SendAndReceiveFileDescriptor`, `LlvmLibcSendMsgRecvMsgTest.MsgCmsgCloexec`, `LlvmLibcSendMsgRecvMsgTest.SendFails`, `LlvmLibcSendMsgRecvMsgTest.RecvFails`.
- Fixtures/helpers/data structures: `LlvmLibcSendMsgRecvMsgTest LIBC_NAMESPACE::testing::ErrnoCheckingTest`, `struct cmsghdr`, `struct msghdr`, `struct iovec`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::sendmsg`, `LIBC_NAMESPACE::recvmsg`, `LIBC_NAMESPACE::socketpair`, `LIBC_NAMESPACE::getsockopt`, `LIBC_NAMESPACE::close`, `LIBC_NAMESPACE::fcntl`, `LIBC_NAMESPACE::memcpy`, `LIBC_NAMESPACE::memset`, `CMSG_FIRSTHDR`, `CMSG_NXTHDR`, `CMSG_ALIGN`, `CMSG_LEN`, `CMSG_SPACE`, `CMSG_DATA`.

## Control Flow
The test binary runs independent cases: LlvmLibcSendMsgRecvMsgTest.SucceedsWithSocketPair, LlvmLibcSendMsgRecvMsgTest.CmsgDetails, LlvmLibcSendMsgRecvMsgTest.SendAndReceiveFileDescriptor, LlvmLibcSendMsgRecvMsgTest.MsgCmsgCloexec, LlvmLibcSendMsgRecvMsgTest.SendFails, LlvmLibcSendMsgRecvMsgTest.RecvFails. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `hdr/fcntl_macros.h`, `hdr/sys_socket_macros.h`, `hdr/types/struct_cmsghdr.h`, `src/fcntl/fcntl.h`, `src/string/memcpy.h`, `src/string/memset.h`, `src/sys/socket/getsockopt.h`, `src/sys/socket/recvmsg.h`, `src/sys/socket/sendmsg.h`, `src/sys/socket/socketpair.h`, `src/unistd/close.h`, `src/__support/CPP/scope.h`, `test/UnitTest/ErrnoCheckingTest.h`, `test/UnitTest/ErrnoSetterMatcher.h`, `... plus 2 more`.
- Direct target/helper calls: `LIBC_NAMESPACE::sendmsg`, `LIBC_NAMESPACE::recvmsg`, `LIBC_NAMESPACE::socketpair`, `LIBC_NAMESPACE::getsockopt`, `LIBC_NAMESPACE::close`, `LIBC_NAMESPACE::fcntl`, `LIBC_NAMESPACE::memcpy`, `LIBC_NAMESPACE::memset`, `CMSG_FIRSTHDR`, `CMSG_NXTHDR`, `CMSG_ALIGN`, `CMSG_LEN`, `CMSG_SPACE`, `CMSG_DATA`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/sys/socket/linux`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.
- socket tests allocate kernel file descriptors and must close every descriptor on all paths to avoid test pollution.
- file descriptor lifecycle is a risk because leaked descriptors can affect later tests.
- RAII cleanup is central; changing control flow must preserve cleanup execution.
- ancillary-data layout is ABI-sensitive and must preserve alignment and bounds checks.

## Test/Build Signals
- Assertion surface: ASSERT_THAT, ASSERT_STREQ, ASSERT_EQ, ASSERT_NE, ASSERT_TRUE, ASSERT_LT.
- Uses `ErrnoCheckingTest` so errno success/failure is part of the signal.
- Uses `ErrnoSetterMatcher` `Succeeds`/`Fails` matchers for return-value and errno validation.
