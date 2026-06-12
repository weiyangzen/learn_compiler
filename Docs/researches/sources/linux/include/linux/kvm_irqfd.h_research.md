# Research: sources/linux/include/linux/kvm_irqfd.h

## Purpose
`kvm_irqfd.h` declares KVM's in-kernel irqfd bookkeeping objects. irqfd lets an `eventfd` inject interrupts into a guest, avoiding round trips through userspace for common device-notification paths.

## Important APIs/Data Structures
`struct kvm_kernel_irqfd` stores the eventfd context, waitqueue entry, routed IRQ entry, sequence counter, GSI, work items for injection and shutdown, irq-bypass producer/consumer links, and optional resampling state. `struct kvm_kernel_irqfd_resampler` groups level-triggered irqfds for the same GSI and owns a `struct kvm_irq_ack_notifier` used to deassert and notify resamplefds after guest acknowledgement.

## Control Flow
The header only defines state. The runtime path is eventfd notification to a waitqueue callback, conversion through `irq_entry`, queued injection work when needed, and optional level-triggered resampling on IRQ acknowledgement. Resampler lists are RCU-visible but modified under the KVM irqfd resampler lock described in comments.

## Dependencies
It includes `linux/kvm_host.h` for KVM core structures, IRQ routing, vCPU references, and `linux/poll.h` for waitqueue/poll integration. The structures also depend on eventfd, workqueue, list, irq-bypass, and seqcount types made available through included KVM headers.

## Integration Points
KVM irqfd setup and teardown code fills these structures when userspace issues irqfd ioctls. Virtio/vhost and other accelerated device paths may connect through irq-bypass fields. IRQ routing updates use the sequence-protected `irq_entry`.

## Risks
The major risks are stale IRQ routing during concurrent route updates, unsafe list traversal during resampler teardown, missed deassertion for level interrupts, and lifetime bugs between eventfd contexts and shutdown work. The shared resampler source ID means grouping by GSI must be correct.

## Test/Build Signals
Build coverage requires KVM irqfd support and the eventfd/workqueue infrastructure. Runtime validation comes from KVM irqfd selftests, device-assignment or vhost interrupt tests, level-triggered interrupt resampling tests, and route-update race tests.
