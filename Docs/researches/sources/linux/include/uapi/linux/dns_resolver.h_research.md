# Research: sources/linux/include/uapi/linux/dns_resolver.h

## Purpose
This header defines the binary payload format for the Linux DNS resolver key type when returning server-list records. It lets kernel and userspace distinguish textual resolver output from structured server records.

## Important APIs/data structures
`enum dns_payload_content_type` currently defines `DNS_PAYLOAD_IS_SERVER_LIST`. Address, protocol, source, and lookup status enums classify IPv4 versus IPv6 addresses, UDP versus TCP, record provenance, and lookup outcome.

The binary payload begins with packed `struct dns_payload_header`, whose zero byte marks non-text content. Version 1 server-list payloads use `struct dns_server_list_v1_header`, followed by repeated packed `struct dns_server_list_v1_server` records. Each server record is followed by a non-NUL server name and then address records beginning with `struct dns_server_list_v1_address`.

## Control flow
A resolver producer encodes the header, status, server count, and then each variable-length server and address record. A consumer first checks the leading zero byte, content type, and version, then walks the record stream using `name_len`, `nr_addrs`, and address type lengths.

## Dependencies
The header includes `linux/types.h` and uses fixed-width integer types. It also relies on packed structure layout and little-endian comments for multibyte fields, although the actual annotations are plain integer types.

## Integration points
The ABI is intended for userspace resolver helpers and kernel DNS resolver consumers. It is especially relevant to services that ask the keyring resolver for server lists, such as network filesystem or service discovery code.

## Risks
The format is variable-length and mostly self-delimiting, so malformed `name_len`, `nr_servers`, or `nr_addrs` can make parsers overrun if they do not bounds-check. Consumers must distinguish empty or unavailable records from hard failures using the status enum. Future versions can add payload encodings, so version checks should not be skipped.

## Test/build signals
Build tests should verify packed structure sizes remain stable. Parser tests should cover IPv4 and IPv6 address records, zero-server payloads, all lookup status categories, truncated names, and inconsistent address counts.
