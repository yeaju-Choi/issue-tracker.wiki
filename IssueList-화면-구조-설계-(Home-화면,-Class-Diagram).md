# Model

![image](https://user-images.githubusercontent.com/50472122/173485370-f4cc2d13-5a06-4e57-883b-97d9c94c0b59.png)

# ViewModel

![image](https://user-images.githubusercontent.com/50472122/173485421-9dc55347-ed07-4f8f-a534-18c9a61a68fd.png)

# View
![image](https://user-images.githubusercontent.com/50472122/173485433-8bd90d3d-0513-4f71-a8ae-cfe256bb8ad6.png)

# 고민한 점

* UIKit 을 써도 VC 를 최대한 light 하게 만들면 MVVM 을 유지할 수 있을 것이다. 

* VC 에 Datasource, Delegate 를 Custom 하게 선언해서 따로 선언하지 않고 바로 VC 에서 Protocol 로 채택할 것이다.
  * CollectionView 에서 Datasource 를 갈아 끼울 일이 없고, ViewModel 에서 변경 된 사항을 view 에 Refrash 할 때 한 단계가 더 거쳐지기 때문이다. 
  * 그럼에도 불구하고 Custom 으로 빼자는 의견은 그렇게 하게되면 VC 에 코드가 extension 만큼 줄게 되어 Light 해질 것이다. 
