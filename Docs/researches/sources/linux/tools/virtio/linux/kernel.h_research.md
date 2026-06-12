# Research: sources/linux/tools/virtio/linux/kernel.h

## Purpose
Central userspace kernel compatibility header for tools/virtio tests, supplying allocation, logging, alignment, type, and helper macros.

## Important APIs/data structures
Important declarations/macros include `#define KERNEL_H`, `#define CONFIG_SMP`, `#define PAGE_SIZE getpagesize()`, `#define PAGE_MASK (~(PAGE_SIZE-1))`, `#define PAGE_ALIGN(x) ((x + PAGE_SIZE - 1) & PAGE_MASK)`, `#define READ                    0`, `#define WRITE                   1`, `#define virt_to_phys(p) ((unsigned long)p)`, `#define phys_to_virt(a) ((void *)(unsigned long)(a))`, `#define page_to_phys(p) ((dma_addr_t)(unsigned long)(p))`.

Observed top-level signals: `#define KERNEL_H`, `#define CONFIG_SMP`, `#define PAGE_SIZE getpagesize()`, `#define PAGE_MASK (~(PAGE_SIZE-1))`, `#define PAGE_ALIGN(x) ((x + PAGE_SIZE - 1) & PAGE_MASK)`, `static inline void kfree(void *p)`, `static inline void free_pages_exact(void *p, size_t s)`, `static inline unsigned long __get_free_page(gfp_t gfp)`, `static inline void free_page(unsigned long addr)`, `static inline bool is_vmalloc_addr(const void *x)`, `static inline void synchronize_rcu(void)`.

## Control flow
This file has no independent runtime loop; it is included by imported kernel virtio/vhost code or tests during compilation.

## Dependencies
Direct dependencies: `#include <stdbool.h>`, `#include <stdlib.h>`, `#include <stddef.h>`, `#include <stdio.h>`, `#include <string.h>`, `#include <assert.h>`, `#include <stdarg.h>`, `#include <linux/compiler.h>`.

## Integration points
It is part of the local shim layer that lets kernel virtio headers and driver code compile in userspace under tools/virtio.

## Risks
Stub semantics may be weaker than real kernel semantics, especially for ordering, allocation, DMA, and locking APIs. Keep userspace-only assumptions out of shared kernel code.

## Test/build signals
The relevant signal is successful compilation of `virtio_test`, `vringh_test`, `vhost_net_test`, and ringtest variants that include this shim.
