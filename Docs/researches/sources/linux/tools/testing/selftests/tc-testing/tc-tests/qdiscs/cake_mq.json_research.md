# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/cake_mq.json

## Purpose

`cake_mq.json` validates the multi-queue CAKE qdisc. Its 25 cases mirror many CAKE option tests while also checking multi-queue parent/child behavior and failure paths specific to `cake_mq`.

## Important APIs/Data Structures

The file is a JSON array of tc-testing cases using `tc qdisc add|replace|change|del|show` and `tc class show` on `$ETH`. It tests `cake_mq` root creation and CAKE-like options including bandwidth, RTT, diffserv modes, host isolation, NAT, wash, split-GSO, ack filtering, memlimit/PTM, fwmark/ATM, overhead/MPU, conservative ingress, and class display. The regexes accept either the root `cake_mq 1:` line or per-queue `cake 0: parent 1:[1-4]` lines.

## Control Flow

Positive cases create `cake_mq` on a four-queue device and verify that both the parent and child qdiscs serialize the requested settings. Mutation cases replace/change the root configuration. Negative cases expect exit `2` when using unsupported `autorate-ingress`, trying to mutate or replace a sub-qdisc under `cake_mq`, or installing `cake_mq` on a single-queue device.

## Dependencies

The tests require `nsPlugin`, `$TC`, `$ETH`, a device setup that can expose four queues for most cases and one queue for the single-queue rejection case, plus kernel/iproute2 support for `cake_mq`. They depend on CAKE child qdisc output and class reporting.

## Integration Points

This file integrates CAKE option parsing with multi-queue root scheduling, automatic child qdisc management, class listing, and device queue-count validation. It also confirms that sub-qdiscs managed by `cake_mq` cannot be independently replaced by unrelated qdiscs.

## Risks

The most important risk is test environment shape: `$ETH` must have the intended queue count for the positive and negative cases. Regexes are intentionally broad enough for root or child lines, but formatting or queue numbering changes can still fail them. Unsupported hardware/offload combinations may affect multi-queue setup.

## Test/Build Signals

Signals include valid JSON, 25 collected `cake_mq` tests, 21 expected successes and four expected exit `2` failures, root/child qdisc output containing the requested settings, and a `class cake_mq` entry when classes are shown.
