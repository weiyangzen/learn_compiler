# Research: sources/linux/include/net/netfilter/nf_conntrack_core.h

## Purpose
This header declares internal conntrack core lifecycle, confirmation, tuple inversion, locking, timeout/status mutation, and tuple printing helpers.

## Important APIs and Data Structures
APIs initialize and clean per-net conntrack state, initialize/finalize protocol support and global core state, invert tuples, find tuple hashes, confirm skbs, print tuples, lock conntrack buckets, assert expectation-lock ownership, set/change timeouts, and change status bits. It also declares `nf_conntrack_locks`, `nf_conntrack_expect_lock`, and lock count constants.

## Control Flow
Conntrack init starts global structures, initializes protocol/pernet state, and ends setup. Packet paths call `nf_conntrack_confirm()` to confirm new conntracks unless skb has no conntrack attached. Cleanup reverses per-net and global state. Timeout and status helpers centralize mutation of conntrack lifetime fields.

## Dependencies
It depends on conntrack tuples/objects, sk_buffs, seq_file, spinlocks, lockdep, net namespaces, and protocol initialization code.

## Integration Points
This is an internal integration header between core conntrack, protocol trackers, netfilter hooks, expectations, and seq/debug output.

## Risks
Lock ordering around bucket locks and expectation lock is critical. Confirmation must only happen for valid unconfirmed conntracks; timeout/status changes must preserve event and GC semantics.

## Test and Build Signals
Build signals are conntrack core builds. Runtime signals include successful init/cleanup, confirmed flows inserted once, tuple inversion correctness, and no lockdep warnings under concurrent flow creation/removal.
