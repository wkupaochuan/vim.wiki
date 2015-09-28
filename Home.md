Welcome to the vim wiki!
## 目录树
http://www.vim.org/scripts/script.php?script_id=1658
然后解压，解压缩后把plugin,doc,syntax,nerdtree_plugin四个目录复制到/usr/share/vim/vim73/目录下，即可完成安装。
进入vim后 :NERDTree开启

如何使用
* 在终端界面，输入vim
* 输入  :NERDTree ，回车



1. 在终端界面，输入vim
2. 输入  :NERDTree ，回车
3. 进入当前目录的树形界面，通过h，j键或者小键盘上下键，能移动选中的目录或文件
4. 按u键到上级目录，按o键打开或者关闭文件。目录前面有+号，摁Enter会展开目录，文件前面是-号，摁Enter会在右侧窗口展现该文件的内容，并光标的焦点focus右侧。
5. ctr+w+h  光标focus左侧树形目录，ctrl+w+l 光标focus右侧文件显示窗口。多次摁 ctrl+w，光标自动在左右侧窗口切换
6. 光标focus左侧树形窗口，摁? 弹出NERDTree的帮助，再次摁？关闭帮助显示
7. 输入:q回车，关闭光标所在窗口

## 代码折叠
VIM代码折叠方式可以用"foldmethod"选项来设置，如: set foldmethod=indent

有6种方式来折叠代码

1. manual //手工定义折叠
2. indent //用缩进表示折叠
3. expr　 //用表达式来定义折叠
4. syntax //用语法高亮来定义折叠
5. diff   //对没有更改的文本进行折叠
6. marker //用标志折叠

 

vim 配置文件分为全局配置文件和用户配置文件

1. 全局配置文件查找，在.vim 中输入:echo $VIM,一般为：/usr/share/vim/vimrc
2. 用户配置文件在用户主目录下，如：/home/abeen/.vimrc

在vimrc文件中设置折叠方式：如set foldmethod=indent

 

选定折叠方式后，就可以使用折叠命令进行折叠操作了．常用的折叠方式为indent和marker．

indent折叠命令
indent方式，vim会自动利用缩进进行折叠，我们可以使用现成的折叠成果．
我们可以在折叠处输入以下命令：

zc 折叠
zC 对所在范围内所有嵌套的折叠点进行折叠
zo 展开折叠
zO 对所在范围内所有嵌套的折叠点展开
[z 到当前打开的折叠的开始处。
]z 到当前打开的折叠的末尾处。
zj 向下移动。到达下一个折叠的开始处。关闭的折叠也被计入。
zk 向上移动到前一折叠的结束处。关闭的折叠也被计入。