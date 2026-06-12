# Research: sources/linux/tools/include/uapi/linux/tcp.h

## Purpose
This header defines the Linux userspace TCP ABI: TCP wire header layout, socket option numbers, `TCP_INFO` statistics, MD5 signature structures, timestamping netlink stats, and zero-copy receive options.

## Important APIs/Data Structures
`struct tcphdr` models the TCP packet header with endian-specific bitfields. `union tcp_word_hdr` and `tcp_flag_word()` support flag-word access. Socket options include `TCP_NODELAY`, keepalive controls, `TCP_INFO`, congestion control, repair, Fast Open, ULP, MD5, `TCP_ZEROCOPY_RECEIVE`, `TCP_INQ`, and transmit delay. `struct tcp_info` reports connection state, congestion state, retransmission, RTT, pacing, delivery, byte, and window metrics. Other structures include `tcp_repair_opt`, `tcp_repair_window`, `tcp_md5sig`, `tcp_diag_md5sig`, and `tcp_zerocopy_receive`.

## Control Flow
There is no implementation. Runtime flow comes from socket APIs: applications use `setsockopt()` and `getsockopt()` with the defined option numbers and parse returned structures according to kernel support.

## Dependencies
It includes `<linux/types.h>`, `<asm/byteorder.h>`, and `<linux/socket.h>`. Correct packet header interpretation depends on byteorder macros.

## Integration Points
It integrates with networking applications, diagnostics such as `ss`, TCP repair/checkpoint tools, routing metrics, timestamping stats, and kernel TCP instrumentation.

## Risks
`struct tcphdr` bitfield layout is endian-sensitive. `struct tcp_info` has grown over time, so callers must pass and check buffer lengths carefully. Repair, MD5, and zero-copy options are privilege- and state-sensitive.

## Test/Build Signals
Build signals include socket tools compiling against the header. Runtime validation includes `getsockopt(TCP_INFO)`, setting common TCP options, diagnostic dumps, and feature-specific tests for Fast Open, repair, MD5, and zero-copy receive where supported.
