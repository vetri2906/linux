## **To compile kernel module:**

kernel module directory = /lib/modules/$(uname -r)

make -C <kernel directory></kernel> M=$PWD modules

make -C /lib/modules/$(uname -r)/build M=$PWD modules
