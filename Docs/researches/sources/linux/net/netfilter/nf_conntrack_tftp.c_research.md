# Research: sources/linux/net/netfilter/nf_conntrack_tftp.c

## Purpose
This module implements the TFTP conntrack helper. It watches initial RRQ/WRQ UDP requests and creates an expectation for the server's data connection, with optional NAT hook processing.

## Important APIs/Data Structures
- `tftp_help()` is the helper callback for UDP TFTP control traffic.
- `nf_nat_tftp_hook` is an exported RCU function pointer used by NAT support.
- `tftp_exp_policy` allows one expected connection with a five-minute timeout.
- `tftp[]` stores IPv4 and IPv6 helper registrations for configured ports.

## Control Flow
The helper reads a TFTP header after the UDP header. For read and write requests, it allocates an expectation based on the reply tuple: same L3 family, UDP protocol, server/client addresses from the reply direction, and destination UDP port from the reply tuple. If a NAT hook exists and the conntrack is NATed, the hook handles expectation setup/rewrite; otherwise `nf_ct_expect_related()` installs it. Data, ACK, error, and unknown opcodes are only debug-logged.

## Dependencies
Dependencies include UDP/TFTP headers, conntrack helper and expectation APIs, event/debug support, module parameters, and optional NAT hook implementation.

## Integration Points
Module init registers IPv4 and IPv6 UDP helpers for configured ports, defaulting to `TFTP_PORT`. The helper alias supports autoloading. NAT TFTP modules use `nf_nat_tftp_hook`.

## Risks
The helper only inspects the first TFTP header in the skb and does not validate filename/mode payloads. Expectation allocation or insertion failure drops the request, which is correct for helper consistency but user-visible. NAT correctness depends on the external hook.

## Test/Build Signals
Tests should cover RRQ and WRQ expectation creation, IPv4/IPv6 helper registration, custom ports, NAT hook path, allocation/insertion failure, and non-request opcodes being accepted without expectations.
